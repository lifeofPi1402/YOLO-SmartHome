# YoloHome - Smart Home IoT & AI

**YoloHome** is a smart-home system based on the *AI and IoT for Smart Homes* course (OhStem). It consists of four components:

| Directory | Role |
|---|---|
| `Database/` | MySQL: tables, stored procedures, triggers, events, and demo data |
| `Backend/` | Node.js (Express + Socket.IO): REST API, authorization, Adafruit IO MQTT, automation, voice, and FaceAI |
| `Frontend/` | Web dashboard (HTML + ES modules) |
| `Gateway/` | Python: Serial ⇄ MQTT bridge between Yolo:Bit hardware and Adafruit IO ([protocol](Gateway/PROTOCOL.md)) |

```
Yolo:Bit ⇄ Serial ⇄ Gateway ⇄ MQTT (Adafruit IO) ⇄ Backend ⇄ REST + Socket.IO ⇄ Frontend
                                                      ⇅
                                                    MySQL
```

---

## Table of Contents
- [Architecture & Technology](#architecture--technology)
- [Installation & Startup](#installation--startup)
- [API Endpoints](#api-endpoints)
- [Socket.IO Events](#socketio-events)
- [Testing with Thunder Client](#testing-with-thunder-client)

---

## Architecture & Technology

* **Runtime:** Node.js 18+ (Express 5, Socket.IO)
* **Database:** MySQL 8 (MariaDB 10.6+ is also compatible)
* **IoT communication:** MQTT via Adafruit IO. Feed formats are documented in [Gateway/PROTOCOL.md](Gateway/PROTOCOL.md).
* **Security:** JWT, bcrypt password hashing, salted SHA-256 PIN hashing, rate limiting, and RBAC (Owner / Member / Guest)
* **Input validation:** Zod (`middlewares/validate.js`)
* **Automation:** runs on the server (`services/automation.js`) using thresholds for each home (the `Home_Setting` table)

---

## Installation & Startup

### 1. Database (MySQL)

The `.sql` files use `SOURCE` with relative paths, so **they must be run from inside the `Database` directory**. Add `--default-character-set=utf8mb4` to avoid Vietnamese font/encoding issues.

```bash
cd Database
mysql --default-character-set=utf8mb4 -u root -p < init.sql        # recreate the smart_home DB (DELETES existing data)
mysql --default-character-set=utf8mb4 -u root -p < seed_demo.sql   # (optional) demo data
```

> **Already have an existing database?** Do not rerun `init.sql` (it deletes data). Run the migration to add sleep mode and scheduling:
>
> ```bash
> cd Database
> mysql --default-character-set=utf8mb4 -u root -p < migrations/2026-11-05_sleep_schedule.sql
> ```

The demo data includes these accounts; all passwords are `123456`:

- `owner@yolohome.local` (owner)
- `member@yolohome.local` (member)
- `guest@yolohome.local` (guest)

It also includes a "Demo House" with RGB lights, a fan, a buzzer, a sensor group (temperature, humidity, light, and PIR), 24 hours of data, and a "Main Door" with PIN `1234`.

> Using MySQL Workbench: open and run `smart_home.sql`, `functions.sql`, `procedures.sql`, `triggers.sql`, `roles_permissions.sql`, `events.sql`, and then `seed_demo.sql` in order.

### 2. Backend

```bash
cd Backend
cp .env.example .env      # then fill in real values (see comments in the file)
npm install
npm run dev               # reload on code changes; for normal operation: npm start
```

The **required** variables in `.env` are:

- `JWT_SECRET`
- `DB_PASSWORD`
- `MQTT_USERNAME`
- `MQTT_KEY`

Other important variables:

| Variable | Meaning |
|---|---|
| `IOT_API_KEY` | Key for the Gateway, camera, or keypad to call APIs using the `x-iot-key` header. Leave it empty to disable. |
| `MQTT_HOME_ID` | The home (Home_ID) associated with real hardware. If empty, the home with the smallest ID is used. Other homes run in **simulation** mode: they neither send MQTT commands nor receive MQTT measurements. |
| `NODE_ENV` | In `development`, API errors include a stack trace. By default, it is omitted. |
| `CORS_ORIGIN` | Comma-separated list of Frontend origins. |
| `DOOR_AUTO_LOCK_SECONDS` | Seconds before the door automatically locks again after opening. Default: 10; set to 0 to disable. |
| `LIGHT_NO_MOTION_MINUTES` | Minutes without PIR motion after which lights are automatically turned off. Default: 2. |

The server runs at `http://localhost:3000` (health check: `GET /health`).

### 3. Frontend

```bash
cd Frontend
python3 -m http.server 8000      # open http://localhost:8000
```

### 4. Gateway (when Yolo:Bit hardware is available)

```bash
cd Gateway
python -m venv .venv && .venv/Scripts/activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env             # fill in ADAFRUIT_AIO_USERNAME / ADAFRUIT_AIO_KEY and SERIAL_PORT
python main.py                   # without hardware: set SIMULATE=1 in .env to send random measurements
```

Create all 10 feeds on Adafruit IO according to [Gateway/PROTOCOL.md](Gateway/PROTOCOL.md).

> ⚠️ **Do not commit `.env` files or Adafruit keys.** Old keys have been pushed to a public repository; create new Adafruit IO keys and rotate `JWT_SECRET` / `IOT_API_KEY`.

---

# API Endpoints

All APIs except registration and login require an `Authorization: Bearer <token>` header, unless otherwise noted. An Owner always has full permissions in their own home.

## 1. Authentication

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | ❌ | Register a new account (`email`, `password`, `name`, `displayName`). Passwords are bcrypt-hashed. |
| `POST` | `/api/auth/login` | ❌ | Log in with `email` and `password`. Returns a JWT valid for 7 days. |
| `GET` | `/api/auth/me` | ✅ | Get information about the authenticated user. |

## 2. Home Management

| Method | Endpoint | Permission / Note | Description |
|---|---|---|---|
| `POST` | `/api/homes` | Authenticated | Create a home (`homeName`, `address`). The creator becomes the **Owner**. |
| `GET` | `/api/homes` | Authenticated | List active homes the user belongs to. |
| `GET` | `/api/homes/:homeId` | Member | Get home details. |
| `PUT` | `/api/homes/:homeId` | `HOME_UPDATE` | Update `homeName`, `address`, and `state`. |
| `DELETE` | `/api/homes/:homeId` | Owner | Delete a home. |

## 3. Threshold Settings & Automation Mode

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/settings` | Member | `tempMax`, `humidityMin`, `humidityMax`, `lightMin`, `autoMode`, and active `alerts`. |
| `PUT` | `/api/homes/:homeId/settings` | `DEVICE_MANAGE` | Update the four thresholds. Requires `humidityMin < humidityMax`. |
| `PUT` | `/api/homes/:homeId/settings/mode` | `DEVICE_CONTROL` | `{ "autoMode": true \| false }` |
| `PUT` | `/api/homes/:homeId/settings/sleep` | `DEVICE_MANAGE` | `{ "sleepEnabled", "sleepStart": "22:30", "sleepEnd": "06:00", "overrideMinutes": 30 }` |
| `POST` | `/api/homes/:homeId/settings/sleep-now` | `DEVICE_CONTROL` | `{ "mode": "sleep" \| "awake" \| "auto" }`: sleep now (turn off lights), wake up, or follow the schedule |
| `DELETE` | `/api/homes/:homeId/settings/overrides/:deviceId` | `DEVICE_CONTROL` | Remove manual-command priority for a device and return it to automation |

`GET /settings` also returns `sleepEnabled`, `sleepStart`, `sleepEnd`, `sleeping`, `overrideMinutes`, `overrides` (devices currently under priority hold), and `insight` (the latest automation analysis).

In automatic mode, the server analyzes measurements whenever a new value arrives and rescans every 30 seconds (`services/automation.js`):

| Condition | Action |
|---|---|
| Temperature > `tempMax` / > `tempMax`+2 / > `tempMax`+4 | Alert and buzzer; fan at 50% / 75% / 100% |
| Temperature ≤ `tempMax` - 1 | Turn off the fan (1°C hysteresis prevents rapid toggling around the threshold) |
| Dark (< `lightMin`) **and** motion detected (PIR) | Turn on lights |
| No motion for `LIGHT_NO_MOTION_MINUTES` minutes (default: 2) | Turn off lights, whether bright or dark |
| Motion detected but it is bright | Do not turn lights on; keep an already-on light on (the light's own illumination does not turn it off) |
| Sleep period (`sleepStart`–`sleepEnd`, or a sleep command) | Turn all lights off at the start; keep them off even if dark or motion is detected; buzzer only when > `tempMax`+5 |

**Priority:** voice (4) > web controls, schedules, and sleep mode (3) > automation (1). Each user command holds that device for `overrideMinutes` (default: 30, `services/priority.js`). Automation does not override it, and web schedules are skipped if voice is holding the device. User commands are always executed. Manual control no longer disables automation for the whole home. Holds are stored in server memory and expire after restart.

Each new alert creates a notification for the home owner and an assistant message sent to the LCD.

## 3b. Device Schedules

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/schedules` | `DEVICE_VIEW` | List schedules (`nextRunAt`, `lastResult`: `SUCCESS` / `FAILED` / `SKIPPED` / `MISSED`). |
| `POST` | `/api/homes/:homeId/schedules` | `DEVICE_CONTROL` | Create a schedule (body shown below). |
| `PATCH` | `/api/homes/:homeId/schedules/:scheduleId` | `DEVICE_CONTROL` | `{ "enabled": true \| false }` |
| `DELETE` | `/api/homes/:homeId/schedules/:scheduleId` | `DEVICE_CONTROL` | Delete a schedule. |

```json
{ "deviceId": 2, "action": "TURN_OFF", "afterMinutes": 30 }
{ "deviceId": 1, "action": "TURN_OFF", "runAt": "2026-11-05T22:00:00+07:00" }
{ "deviceId": 1, "action": "TURN_ON", "repeat": true, "time": "18:30", "days": [1, 2, 3, 4, 5] }
{ "deviceId": 2, "action": "SET_SPEED", "speed": 60, "afterMinutes": 10 }
```

`days`: 0 = Sunday … 6 = Saturday. The server scans every 15 seconds (`services/scheduler.js`). If the server is down at the scheduled time and the delay exceeds 10 minutes, the schedule is recorded as `MISSED` instead of running unexpectedly.

## 4. Member Management

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/members` | Member | List members. |
| `POST` | `/api/homes/:homeId/members` | `MEMBER_MANAGE` | Add a member (`email`, `roleName`: `Member` / `Guest`, `expired`). Guests require an expiry date. |
| `PUT` | `/api/homes/:homeId/members/:userId` | `MEMBER_MANAGE` | Change role or extend membership. |
| `DELETE` | `/api/homes/:homeId/members/:userId` | `MEMBER_MANAGE` | Remove a member, revoke their PINs, and disable FaceAI access. |

## 5. Device Management

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/devices` | `DEVICE_VIEW` | List devices, including `availableWorkingState` and `color`. |
| `POST` | `/api/homes/:homeId/devices` | `DEVICE_MANAGE` | Create a device (`deviceName`, `typeCode`: `LIGHT` / `FAN` / `BUZZER` / `SENSOR`). |
| `PATCH` | `/api/homes/:homeId/devices/:deviceId` | `DEVICE_MANAGE` | Update `deviceName`, `connectionState`, `availableWorkingState`, `controllerId`, and `feedKey`. |
| `DELETE` | `/api/homes/:homeId/devices/:deviceId` | `DEVICE_MANAGE` | Delete a device. |
| `POST` | `/api/homes/:homeId/devices/:deviceId/commands` | `DEVICE_CONTROL` | Send a control command (body shown below). |

Command body:

| Device | Body |
|---|---|
| Light | `{"action":"TURN_ON"}`, `{"action":"TURN_OFF"}`, or `{"action":"SET_COLOR","color":"#FF0000"}` |
| Fan | `{"action":"SET_SPEED","speed":0..100}` (integer), `TURN_ON`, or `TURN_OFF` |
| Buzzer | `TURN_ON` or `TURN_OFF` |

Command processing flow:

1. Write the command to `Device_Command` with status `PENDING`.
2. Send it via MQTT and wait for broker acknowledgment.
3. Change the command status to `SUCCESS` or `FAILED`; if `FAILED`, return HTTP 503.
4. Update `Device_State` via trigger.

Homes not associated with hardware (see `MQTT_HOME_ID`) only update state and do not send MQTT. The response in that case includes `"simulated": true`.

## 6. Smart Door

Door names only need to be **unique within a home**, so different homes may both use "Main Door".

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `POST` | `/api/homes/:homeId/doors` | `DEVICE_MANAGE` | Create a door (`doorName`). |
| `GET` | `/api/homes/:homeId/doors` | `DEVICE_VIEW` or `DOOR_UNLOCK` | List doors, including `doorId`, lock status, and `autoLockAt`. |
| `GET` | `/api/homes/:homeId/doors/:doorName/credentials` | `DOOR_MANAGE` | List assigned PINs. |
| `POST` | `/api/homes/:homeId/doors/:doorName/pins` | `DOOR_MANAGE` | Assign a 4–8 digit PIN (`pin`, `targetUserId`, `validFrom`, `validTo`). |
| `POST` | `/api/homes/:homeId/doors/:doorName/verify-pin` | `x-iot-key` **or** `DOOR_UNLOCK` | Enter a PIN to unlock. Five failed attempts within 10 minutes returns 429. |
| `PUT` | `/api/homes/:homeId/doors/:doorName/change-pin` | `DOOR_MANAGE` | Change PIN (`currentPin`, `newPin`, `confirmPin`). |
| `DELETE` | `/api/homes/:homeId/doors/:doorName/credentials/:credentialId` | `DOOR_MANAGE` | Revoke a PIN. |
| `POST` | `/api/homes/:homeId/doors/:doorName/unlock` | `DOOR_MANAGE` | Unlock or lock the door remotely (`state`: `locked` / `unlocked`). |
| `GET` | `/api/homes/:homeId/doors/:doorName/attempts` | `DOOR_MANAGE` | View door access history. |

## 7. Artificial Intelligence (AI)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `POST` | `/api/homes/:homeId/ai/face-profiles` | `FACE_MANAGE` | Register a face (`userId`, `faceData`: **exactly 128 numbers**, `validFrom`, `validTo`). |
| `GET` | `/api/homes/:homeId/ai/face-profiles` | `FACE_MANAGE` | List face profiles. |
| `PUT` | `/api/homes/:homeId/ai/face-profiles/:profileId` | `FACE_MANAGE` | Change the validity period. |
| `DELETE` | `/api/homes/:homeId/ai/face-profiles/:profileId` | `FACE_MANAGE` | Delete a profile. |
| `POST` | `/api/homes/:homeId/ai/doors/:doorName/face-recognition` | `x-iot-key` **or** `DOOR_UNLOCK` | `inputFaceVector` with 128 numbers. Euclidean distance ≤ 0.55 (confidence ≥ 75%) unlocks the door. |
| `POST` | `/api/homes/:homeId/ai/voice-commands` | `VOICE_USE` | Vietnamese voice command (`commandDetail`). Response includes `reply` and is sent to the `assistant` feed. |

Example recognized Vietnamese voice commands (keep these exact phrases if you are testing the voice parser):

- "Ơi bật đèn giúp mình", "tắt đèn phòng ngủ"
- "Đổi đèn sang màu xanh dương"
- "Bật quạt 50%", "quạt mức 2", "tắt quạt"
- "Bật còi"
- Scheduling: "Tắt quạt sau 30 phút", "Bật đèn sau 1 tiếng", "Hẹn giờ tắt đèn lúc 10 giờ tối", "Lúc 6h30 sáng bật đèn"
- Sleep mode: "Chúc ngủ ngon", "Tắt đèn đi ngủ" / "Thức dậy", "Tắt chế độ ngủ"

Voice commands for unlocking doors are rejected for safety reasons. Voice commands have the highest priority (see section 3).

## 8. Sensors & IoT Telemetry

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/iot/sensors` | `SENSOR_VIEW` | List sensors and their latest values. |
| `POST` | `/api/homes/:homeId/iot/sensors` | `DEVICE_MANAGE` | Add a sensor (`deviceId`, `dataType`: `Temperature` / `Humidity` / `Light` / `Motion`, `unit`). |
| `GET` | `/api/homes/:homeId/iot/sensors/:sensorId/records` | `SENSOR_VIEW` | Measurement history (`from`, `to`, `limit` ≤ 5000). |
| `POST` | `/api/homes/:homeId/iot/telemetry` | `x-iot-key` | Hardware sends `{ sensorId, value, dataQuality }`. |
| `POST` | `/api/homes/:homeId/iot/sensors/:sensorId/telemetry` | `x-iot-key` or `DEVICE_MANAGE` | Send a test value (`value`, `dataQuality`). |

## 9. Logs & Notifications

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/homes/:homeId/activity-logs` | `LOG_VIEW_ALL` / `LOG_VIEW_OWN` | Activity logs. |
| `GET` | `/api/notifications` | ✅ | The authenticated user's notifications (filter by `status`: `Unread` / `Read`). |
| `PATCH` | `/api/notifications/:id/read` | ✅ | Mark one notification as read. |
| `PATCH` | `/api/notifications/read-all` | ✅ | Mark all notifications as read. |

---

# Socket.IO Events

Connect with `auth: { token }`, then emit `join_home` with `homeId`. The server emits the following events to room `home_<id>`:

| Event | Data |
|---|---|
| `sensor_update` | `{ sensorId, type, value, unit, timestamp }` |
| `device_state_updated` | `{ deviceId, state, color, source }` |
| `door_state_updated` | `{ doorId, doorName, state, source, autoLockAt }` |
| `alerts_updated` | `{ alerts: [{ key, level, message }] }` |
| `settings_updated` | `{ settings }` |
| `assistant_message` | `{ text, timestamp }` |
| `overrides_updated` | `{ overrides: [{ deviceId, source, label, until }] }` |
| `automation_insight` | `{ at, sleeping, items: [{ key, text }] }` |
| `schedules_updated` | `{ schedules: [...] }` |

---

# Testing with Thunder Client

## 1. Log in and obtain a token

If `seed_demo.sql` was run, use a demo account. Otherwise call `POST /api/auth/register` first with body `{ "name", "email", "password" }`.

```http
POST http://localhost:3000/api/auth/login
```

```json
{
  "email": "owner@yolohome.local",
  "password": "123456"
}
```

Copy the `token` value from the response JSON.

## 2. Attach the token to authenticated requests

1. Create a request in Thunder Client.
2. Open the **Auth** tab and select **Bearer Token**.
3. Paste the obtained token and send the request, for example `GET http://localhost:3000/api/homes`.

## 3. Control a device

```http
POST http://localhost:3000/api/homes/1/devices/2/commands
```

```json
{ "action": "SET_SPEED", "speed": 60 }
```

## 4. Register a face vector (Face AI)

```http
POST http://localhost:3000/api/homes/1/ai/face-profiles
```

```json
{
  "userId": 2,
  "faceData": [0.0123, -0.0456, "... exactly 128 numbers ..."],
  "validTo": "2026-12-31"
}
```

| Field | Data type | Description |
|---|---|---|
| `userId` | Integer | Member whose face is being registered. |
| `faceData` | Array\<Number\> (128) | face-api.js descriptor (obtained from the "AI & Recognition" page). |
| `validFrom` / `validTo` | `YYYY-MM-DD` or ISO | Profile validity period (optional). |

## 5. Unlock the door with a PIN from hardware

```http
POST http://localhost:3000/api/homes/1/doors/C%E1%BB%ADa%20ch%C3%ADnh/verify-pin
x-iot-key: <IOT_API_KEY>
```

```json
{ "pin": "1234" }
```
