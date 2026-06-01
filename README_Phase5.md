# SpaceSec Shield — Phase 5: Monitoring Dashboard

Real-time web dashboard that makes the security layer **visible**: live link status,
accepted/rejected counts, average latency, and a colour-coded security-alert feed.
The Satellite Node (Phase 3 logic) reports every packet decision to the dashboard,
so a Phase-4 attack shows up on screen the instant it is rejected.

```
Satellite Node (Phase 3)                 Dashboard (Flask, Ground Station)
  on every packet: accept / reject
  POST JSON  ───────────────────────────►  /api/event   (stores event)
                                            /api/state   ◄──── browser polls every 1s
                                            Chart.js renders flow + alerts
```

## Files in this phase

| File                       | What it is                                                        |
|----------------------------|-------------------------------------------------------------------|
| `dashboard.py`             | Flask backend: `/api/event`, `/api/state`, `/api/reset`, `/`      |
| `templates/index.html`     | Live UI (Chart.js, status banner, alert feed)                     |
| `dashboard_client.hpp/.cpp`| **New** — dependency-free HTTP client the Satellite uses to post  |
| `secure_satellite_node.cpp`| **Modified** — calls `post_security_event()` on each decision     |
| `event_schema.json`        | Documented event contract (Satellite ↔ Dashboard)                 |

> The other Phase-3 files (`handshake`, `crypto`, `packet`, `anti_replay`,
> `secure_ground_station`) are **unchanged**. Only the Satellite gained a hook.

## 1. Dashboard (run on the Ground Station, 192.168.10.10)

```bash
sudo apt update && sudo apt install -y python3-pip
pip3 install flask
python3 dashboard.py            # serves on 0.0.0.0:5000
```

Open `http://192.168.10.10:5000` in a browser. Status starts at **DISCONNECTED**.

Quick smoke test from any VM:
```bash
curl -X POST http://192.168.10.10:5000/api/event \
  -H "Content-Type: application/json" \
  -d '{"type":"REJECTED","reason":"TAG_FAIL","severity":"CRITICAL","session_id":"07EA"}'
```

## 2. Satellite Node (run on 192.168.10.20)

The Satellite now posts events to `192.168.10.10:5000`. Posting is **best-effort**:
if the dashboard is down, each post fails within ~300 ms and the Satellite keeps
running normally (no `-lcurl` dependency — it uses a raw socket).

Build (note the added `dashboard_client.cpp`):
```bash
g++ -std=c++17 secure_satellite_node.cpp handshake.cpp crypto.cpp \
    packet.cpp anti_replay.cpp dashboard_client.cpp \
    -o secure_satellite -lssl -lcrypto
./secure_satellite
```

Ground Station is built exactly as in Phase 3 (unchanged):
```bash
g++ -std=c++17 secure_ground_station.cpp handshake.cpp crypto.cpp \
    packet.cpp -o secure_ground -lssl -lcrypto
./secure_ground
```

> If the dashboard runs somewhere other than `192.168.10.10:5000`, edit the one
> line in `secure_satellite_node.cpp`: `dashboard_init("192.168.10.10", 5000);`

## 3. Live demo (Sub-Task 5 — ties Phases 3–5 together)

1. Start the **dashboard**, then the **Satellite Node**, then the **Ground Station**.
   The handshake completes; valid commands raise the green **Accepted** line.
2. The Ground Station's built-in sequence then sends a replay, a tampered packet,
   and an expired-timestamp packet. Each is rejected by the Satellite and posted:
   - replay → `DUP_NONCE`  → **CRITICAL** (red)
   - tampered → `TAG_FAIL` → **CRITICAL** (red)
   - expired → `REPLAY_TS` → **CRITICAL** (red)
3. The dashboard flashes the banner, the red **Rejected** line jumps, and link
   status flips to **DEGRADED** — the "money shot" for the judges.
4. (Optional) From Kali, inject a raw packet to see `BAD_FORMAT` (MEDIUM):
   ```bash
   echo "CMD: SELF_DESTRUCT" | nc -u 192.168.10.20 9000
   ```
5. Press **Reset** on the dashboard to clear state between runs. Capture a screen
   recording for the submission.

## Severity mapping (set on the Satellite, shown on the dashboard)

| Reason        | Severity  | Meaning                                            |
|---------------|-----------|----------------------------------------------------|
| `OK`          | LOW       | Accepted, authenticated command                    |
| `BAD_FORMAT`  | MEDIUM    | Malformed/truncated packet (e.g. raw `nc` inject)  |
| `REPLAY_TS`   | CRITICAL  | Timestamp outside the freshness window             |
| `DUP_NONCE`   | CRITICAL  | Nonce already seen this session (replay)           |
| `TAG_FAIL`    | CRITICAL  | Poly1305 AEAD tag failed (tampered / forged)       |

The Satellite already **rejects** the packet (Phase 3). The dashboard only
**reports** — it does not enforce.

## Definition of Done

- [x] Dashboard updates in real time (1 s polling)
- [x] Accept / reject events correctly visualised
- [x] Security threats trigger an immediate, correctly-classified alert
- [x] Events logged and visible in the feed
- [x] System stays stable under continuous monitoring (best-effort, non-blocking post)
- [ ] Live demo recorded showing attack → CRITICAL alert  *(record during your run)*
