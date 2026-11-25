# Cloud logic (Lambdas)

How `handle_event` and `check_overstay` behave. **Status: plan, agreed before building (10 Nov 2026).** Field names and payloads come from [`agreed-names-and-formats.md`](agreed-names-and-formats.md); if the two disagree, that file wins.

Decisions baked in:
- Tamper while the lot is `releasing` → stored, **no alert** (the owner is unlocking).
- Every lot write is **conditional on the status just read**; on conflict, re-read and decide again (max 3 tries).
- Telegram failures never block a database write. DynamoDB errors raise → Lambda retries (up to 2).
- One JSON log line per event (measured results).
- Officer flags *stuck releasing*, *unregistered bike* and *left unlocked* are computed by the web app when the page loads (no Lambda involved).
- **Lock state (added 17 Nov):** the solenoid lock's feedback wire reports `lock_closed` / `lock_opened`. Taking the bike with the lock still open → lot `awaiting_lock`, the account is tied to the lot (`pending_lock_lot_id`, no new claims) until `lock_closed`. A lot that never reported lock state counts as closed.

---

## 1. Lot status

```mermaid
stateDiagram-v2
    [*] --> free
    free --> taken: web app - Use this lot (needs bike_present; claim + session, is_open=Y)
    taken --> free: web app - Cancel (delete session)
    taken --> releasing: web app - Unlock / officer Force unlock (end_time, remove is_open)
    releasing --> free: handle_event - bike_left with lock closed
    releasing --> awaiting_lock: handle_event - bike_left with lock OPEN (account tied, reminder)
    awaiting_lock --> free: handle_event - lock_closed (account released)
    releasing --> releasing: owner taps Unlock again (re-send open)
```

## 2. `handle_event` (every ESP32 event, via IoT Rule)

```mermaid
flowchart TD
    A["IoT Rule: space1/lot1/event<br/>{type, space, lot, ts?}"] --> B{"Valid type and fields?"}
    B -- no --> X1["Log and ignore"]
    B -- yes --> C["GetItem lot<br/>space_id=space1, id=space1#lot1"]
    C --> D{"Lot exists?"}
    D -- no --> X2["Log unknown lot, ignore"]
    D -- yes --> E{"type?"}

    E -- bike_arrived --> F["bike_present = true<br/>bike_present_since = now (if not set)"]

    E -- bike_left --> GR{"bike_present already false?"}
    GR -- "yes: repeat" --> GD["Drop: no write, no Telegram<br/>(log bike_left_repeat_dropped)"]
    GR -- no --> G{"lot status?"}
    G -- "releasing + lock closed" --> G1["status = free, bike_present = false<br/>remove bike_present_since, user_id, session_id"]
    G -- "releasing + lock OPEN" --> G4["status = awaiting_lock, awaiting_lock_since = now<br/>keep user_id; user.pending_lock_lot_id = lot"]
    G4 --> T3["No message yet: check_overstay reminds<br/>only if still open after LOCK_REMINDER_MINUTES"]
    G -- "taken + lock OPEN" --> G5["bike_present = false, remove bike_present_since<br/>no record, no alert (cyclist still locking up)"]
    G -- "taken + lock closed" --> G2["bike_present = false, remove bike_present_since<br/>put tamper event: lot_id + session_id"]
    G2 --> T1["Telegram owner:<br/>bike left without unlock (suspected theft)"]
    G -- "free / awaiting_lock" --> G3["bike_present = false<br/>remove bike_present_since"]

    E -- tamper --> TC{"New episode?<br/>set last_tamper_at = now IF missing<br/>or older than TAMPER_COOLDOWN_SECONDS"}
    TC -- "no: repeat within cooldown" --> TD["Drop: no row, no Telegram<br/>(log tamper_repeat_dropped)"]
    TC -- yes --> H{"lot status?"}
    H -- "taken + lock closed" --> H1["put tamper event: lot_id + session_id"]
    H1 --> T2["Telegram owner:<br/>someone is tampering with your bike"]
    H -- "releasing / taken + lock OPEN" --> H2["put tamper event: lot_id + session_id<br/>notified = false, no alert (owner unlocking / still locking up)"]
    H -- "free / awaiting_lock" --> H3["put tamper event: lot_id only<br/>notified = false, no alert (no bike of theirs)"]

    E -- lock_opened --> K1["lock_closed = false"]
    E -- lock_closed --> K{"lot status?"}
    K -- awaiting_lock --> K2["status = free, lock_closed = true<br/>remove user_id, session_id, awaiting_lock_since<br/>remove user.pending_lock_lot_id"]
    K2 --> T4["Telegram 'lock closed, thanks'<br/>only if a reminder was sent"]
    K -- other --> K3["lock_closed = true<br/>(after a claim: bike confirmed locked)"]

    G1 --> W{"Write condition<br/>status / lock state unchanged,<br/>bike_present still true?"}
    G4 --> W
    G2 --> W
    G5 --> W
    G3 --> W
    K2 --> W
    W -- "no: lot changed meanwhile" --> C
    W -- yes --> L["Log one JSON line"]
    F --> L
    T1 --> L
    T2 --> L
    T3 --> L
    T4 --> L
    H2 --> L
    H3 --> L
    GD --> L
    K1 --> L
    K3 --> L
    TD --> L
```

**Tamper de-duplication:** the ESP32 already sends at most one `tamper` per 60 s per lot (threshold + cooldown). The cloud repeats the rule as a safety net: the cooldown check is one atomic conditional write on the lot, so even 10 parallel Lambda runs for the same burst produce exactly **one** tamper row and **one** Telegram. Suspected theft (`bike_left` while `taken`) is not subject to the cooldown.

Conditional writes: lot updates carry `ConditionExpression: status = :read_status AND attribute_exists(id)`; the two `releasing` and two `taken` branches of `bike_left` also check the lock state they read, and every `bike_left` write checks `bike_present` is still true (or missing), so a repeated or parallel `bike_left` sends at most one theft alert. A failed condition means the lot changed between our read and write (the owner just tapped Unlock, or the lock just closed), so we re-read and take the right branch. This prevents a false theft alert and a wrongly tied account. Max 3 tries, then log and stop.

## 3. `check_overstay` (EventBridge Scheduler: every 1 min demo, 15 min deployment)

Each tick runs two checks: **(a) overstay** and **(b) lock reminders**.

```mermaid
flowchart TD
    A["Scheduler tick"] --> B["(a) Query open-sessions index<br/>is_open = Y and start_time older than limit<br/>(all pages)"]
    B --> D["For each session"]
    D --> S{"Lot still has the bike?"}
    S -- "no: suspected theft,<br/>already alerted" --> D
    S -- yes --> E["Set overstay_notified_at = now<br/>only if not already set"]
    E --> F{"Update succeeded?"}
    F -- "no: already flagged" --> D
    F -- yes --> H{"Owner has telegram_chat_id<br/>and bot token set?"}
    H -- no --> D
    H -- yes --> J["Telegram owner:<br/>parked for X, please collect it"]
    J --> D

    A --> R["(b) Scan lots: lock_closed = false,<br/>no lock_reminded_at,<br/>status awaiting_lock or taken"]
    R --> R1{"status?"}
    R1 -- awaiting_lock --> R2{"awaiting_lock_since older<br/>than LOCK_REMINDER_MINUTES?"}
    R1 -- "taken + bike present" --> R3{"claim time (session start)<br/>older than LOCK_REMINDER_MINUTES?"}
    R2 -- yes --> R4["Set lock_reminded_at = now<br/>only if lot unchanged"]
    R3 -- yes --> R4
    R4 --> R5["One Telegram:<br/>lock still open, please close it /<br/>your bike isn't locked yet"]
    R2 -- no --> RZ["Wait for next tick"]
    R3 -- no --> RZ
```

## 4. Telegram alert (helper in both Lambdas)

```mermaid
flowchart LR
    A["Need to alert owner"] --> B["GetItem sbp-users<br/>telegram_chat_id"]
    B --> C{"chat id and token set?"}
    C -- no --> D["Skip, log, notified = false"]
    C -- yes --> E["GetItem sbp-spaces: address<br/>time in SGT (UTC+8)"]
    E --> F["POST api.telegram.org sendMessage<br/>5 s timeout, standard library only"]
    F --> G{"OK?"}
    G -- yes --> H["notified = true"]
    G -- no --> I["Log error, notified = false<br/>(never blocks the DB write)"]
```

## 5. Officer view flags (web app, computed on page load)

```mermaid
flowchart TD
    A["Officer dashboard loads"] --> B["Query lots per space<br/>+ open sessions (open-sessions index)"]
    B --> C{"Per lot / session"}
    C --> D["Suspected abandoned:<br/>session has overstay_notified_at"]
    C --> E["Stuck releasing:<br/>status = releasing and session end_time<br/>older than RELEASE_TIMEOUT_MINUTES"]
    C --> F["Unregistered bike:<br/>status = free, bike_present = true,<br/>bike_present_since older than UNREGISTERED_LIMIT_MINUTES"]
    C --> G["Left unlocked:<br/>status = awaiting_lock and awaiting_lock_since<br/>older than RELEASE_TIMEOUT_MINUTES"]
    C --> H["Claimed but not locked:<br/>status = taken, bike_present,<br/>lock_closed = false, lock_reminded_at set"]
    C --> I["Suspected theft:<br/>status = taken and bike_present = false"]
```

## 5b. Example: cyclist rides off with the lock open

```mermaid
sequenceDiagram
    participant C as Cyclist
    participant W as Web app
    participant ESP as ESP32
    participant HE as handle_event
    participant DB as DynamoDB

    C->>W: Unlock
    W->>DB: lot -> releasing, close session
    W->>ESP: open (via IoT Core)
    ESP->>HE: lock_opened
    HE->>DB: lock_closed = false
    C->>C: takes bike, forgets the cable
    ESP->>HE: bike_left
    HE->>DB: lot -> awaiting_lock (keeps user_id), user.pending_lock_lot_id = lot
    HE-->>C: Telegram: lock still open, please close it
    C->>W: tries "Use this lot" elsewhere
    W-->>C: Blocked: close the lock at lot 1 first
    C->>C: comes back, clicks the cable in
    ESP->>HE: lock_closed
    HE->>DB: lot -> free, remove pending_lock_lot_id
    HE-->>C: Telegram: lock closed, thanks
```

## 6. Example: tamper on a parked bike

```mermaid
sequenceDiagram
    participant ESP as ESP32 (space1)
    participant IoT as IoT Core + Rule
    participant HE as handle_event
    participant DB as DynamoDB
    participant TG as Telegram
    participant C as Cyclist phone

    ESP->>IoT: space1/lot1/event {type: tamper, ts}
    IoT->>HE: {type: tamper, space: space1, lot: lot1, ts}
    HE->>DB: GetItem sbp-lots (space1, space1#lot1)
    DB-->>HE: status = taken, user_id, session_id
    HE->>DB: GetItem sbp-users, sbp-spaces
    HE->>TG: sendMessage(chat_id, "Tampering at ... 14:05")
    TG-->>C: Alert
    HE->>DB: PutItem sbp-tamper-events (lot_id, session_id, notified = true)
    HE->>HE: log JSON line (latency_ms)
```

## 7. Example: unlock racing with bike_left (why writes are conditional)

```mermaid
sequenceDiagram
    participant W as Web app
    participant HE as handle_event
    participant DB as DynamoDB

    HE->>DB: GetItem lot (status = taken)
    W->>DB: lot -> releasing (owner tapped Unlock)
    HE->>DB: Update lot ... IF status = taken
    DB-->>HE: ConditionalCheckFailed
    HE->>DB: GetItem lot again (status = releasing)
    HE->>DB: Update lot -> free IF status = releasing
    Note over HE: No false theft alert
```

## 8. Logging (measured results)

One JSON line per handled event or overstay run, e.g.

```json
{"fn": "handle_event", "type": "tamper", "lot_id": "space1#lot1", "status": "taken",
 "action": "alert", "notified": true, "received_at": "2026-11-10T06:05:01Z",
 "device_ts": 1762754700580, "latency_ms": 420}
```

CloudWatch Logs Insights queries over these give event counts, alert success rate, and ESP32-to-cloud latency (when the ESP32 sends `ts`).

## 9. Scenario walkthroughs (reviewed 17 Nov)

Start: lot `space1#lot1` `free`, `bike_present=false`, `lock_closed=true` (the cable's metal piece is stored in the lock). Demo limits: overstay 2 min, lock reminder 1 min, release timeout 2 min, unregistered 2 min, tamper cooldown 60 s.

**1. Park and lock.** `bike_arrived` → `bike_present=true`, `bike_present_since`. Claim (web app; needs bike present, lot free, no `pending_lock_lot_id`) → lot `taken`, `user_id`, `session_id`; session open (`is_open=Y`). `open` → `lock_opened` (`lock_closed=false`). Metal piece pushed in → `lock_closed` (`lock_closed=true`, page shows "Locked ✓"). Never pushed in → after 1 min one "not locked yet" Telegram + officer flag *Claimed but not locked*.

**2. Unlock and close properly.** Unlock → lot `releasing`, session `end_time`, `is_open` removed → `open` → `lock_opened`. Metal piece pushed back in → `lock_closed`. `bike_left` → lot `free`. Either order works: if the bike leaves first, the lot is briefly `awaiting_lock` and the `lock_closed` a few seconds later frees it **with no messages** (reminder only after 1 min).

**3. Tampering.** One shaking episode → one tamper row + one Telegram (taken), repeats within 60 s dropped (ESP32 cooldown + cloud `last_tamper_at`). Free lot → row without session, no alert. Releasing → row with session, no alert (owner). Bike gone while `taken` → suspected theft row + Telegram, lot stays `taken` (officer flag *Suspected theft*); no later "please collect" overstay message; Unlock / Force unlock then frees the lot directly.

**4. Unregistered bike.** `bike_arrived` on a `free` lot, no claim → officer flag *Unregistered bike* after 2 min; tamper logged without alert; `bike_left` clears it.

**5. Abandoned bike.** `check_overstay` flags open sessions older than 2 min once (`overstay_notified_at`) and Telegrams the owner (flag kept as history after unlock). Skipped if the bike already left. Unregistered abandoned bikes = scenario 4.

**6. Unlock but forgot to lock.** `bike_left` with lock open → lot `awaiting_lock`, account tied (`pending_lock_lot_id`, claims blocked), page prompt immediately. Still open after 1 min → one Telegram reminder. After 2 min → officer flag *Left unlocked*. `lock_closed` (cyclist or staff) → lot `free`, account released, "thanks" (because a reminder was sent).

## 10. Testing plan

- **Unit tests** (`lambdas/tests/`, pytest + moto, dev-only, not deployed): one test per branch of diagrams 2 and 3, plus the race in diagram 7. Telegram is faked.
- **Test data:** `infra/test_data.sh` puts `space1`, `space1#lot1` and a test user (create-only), plus a reset. Replaced later by `webapp/load_starting_data.py`.
- **End-to-end on AWS:** `aws iot-data publish` events, simulate claim/unlock with CLI writes, check DynamoDB, logs and Telegram.

## Where the code is (built 12 Nov)

| File | Contents |
|---|---|
| `lambdas/handle_event/handler.py` | diagram 2 + the race retry (diagram 7) |
| `lambdas/check_overstay/handler.py` | diagram 3 |
| `lambdas/shared/sbp_common.py` | time, JSON logging, DynamoDB tables, Telegram helper (diagram 4); zipped into both Lambdas by `infra/lambdas.tf` |
| `lambdas/tests/` | 46 unit tests (pytest + moto) |
| `infra/test_data.sh` | test data + web-app stand-ins (`load`, `claim`, `unlock`, `show`, `reset`) |

Run the unit tests (from `lambdas/`): `python -m venv .venv`, install `requirements-dev.txt`, then `python -m pytest tests -q`. See `infra/README.md` for the end-to-end test on AWS.
