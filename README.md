# VegiSafe – Vegetable Chemical Detection App

Production-style end-to-end system:
- **Mobile**: React Native (Expo Dev Client) + BLE (`react-native-ble-plx`) + charts
- **Backend**: Node.js (Express) API
- **Database**: Supabase (Postgres)
- **Shared logic**: `packages/processing` (risk scoring used by the app)
- **Hardware**: ESP32 BLE example firmware streaming JSON

## Folder structure
- `apps/mobile/`: Expo app (UI + BLE + scanning)
- `apps/api/`: Express API + Supabase schema migration
- `packages/processing/`: shared decision logic (`computeRisk`)
- `hardware/esp32/`: Arduino-style ESP32 BLE firmware
- `docs/`: setup guides

## Quick start (Windows PowerShell)

### 1) Supabase (schema)
- Create a Supabase project.
- Open SQL editor and run:
  - `apps/api/supabase/migrations/001_init.sql`

### 2) Backend API
```powershell
cd apps\api
copy .env.example .env
# edit .env with SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY
npm install
npm run dev
```

API endpoints:
- `GET /health`
- `POST /scans`
- `GET /scans?limit=50&from=2026-01-01T00:00:00.000Z`
- `GET /scans/:id`
- `GET /analytics/summary?from=&to=`

### 3) ESP32 firmware
- Open `hardware/esp32/src/VegiSafe.ino` in Arduino IDE.
- Install ESP32 board support.
- Flash to ESP32.
- Make sure the **UUIDs match** the app:
  - App: `apps/mobile/src/ble/uuids.ts`
  - ESP32: `hardware/esp32/src/VegiSafe.ino`

### 4) Mobile app (Expo Dev Client)
BLE requires a Dev Client (Expo Go can’t load `react-native-ble-plx`).

Configure the API base URL (optional but recommended for scan history persistence):
- Set `EXPO_PUBLIC_API_URL` when starting Metro, for example:
  - Android emulator: `http://10.0.2.2:4000`
  - Physical device (same Wi‑Fi): `http://<your-pc-lan-ip>:4000`

```powershell
cd apps\mobile
npm install

# Build shared logic at least once (creates dist + types)
cd ..\..\packages\processing
npm install
npm run build
cd ..\..\apps\mobile

# Start Metro
npm run start
```

Dev Client build options:
- Local native build: `npx expo prebuild` then `npx expo run:android`
- EAS Dev Client: follow `docs/eas-dev-client.md`

## Notes
- The app scans BLE devices advertising the `VegiSafeBle.serviceUuid`.
- ESP32 sends **newline-delimited JSON** notifications to avoid BLE MTU fragmentation issues.

