# SYNTRACE v2.0

SYNTRACE is a full-stack industrial sensor monitoring and anomaly-detection demo. It includes a React + Vite dashboard, an Express/TypeScript API, SQLite persistence, a live sensor simulator, anomaly/event analysis, event fingerprinting, signal analysis, device settings, and report/export pages.

> **Important:** The simulator is enabled for demonstration. Hardware readings are real only when an ESP32 or another supported sender posts readings to the hardware-ingest API. This prototype is not certified industrial safety equipment.

## Stack
- Frontend: React 19, TypeScript, Vite, Tailwind CSS, Recharts
- API: Node.js 22+, Express, Zod
- Database: SQLite via Node's built-in `node:sqlite`

## Run locally
Requires Node.js 22.16+ and npm.
```bash
npm install
npm run dev
```
Open http://localhost:3000. The server creates `data/syntrace.db` automatically and starts sample-data simulation. No Gemini API key is required for the core app.

## Production
```bash
npm install
npm run build
npm start
```
Set `NODE_ENV=production` and `SYNTRACE_DATA_DIR` to a persistent writable directory.

## Deploy
A Render Blueprint is provided in `render.yaml`. Connect this repository in Render and create a Blueprint. The configured persistent disk uses a paid Starter service plan. Render assigns the public HTTPS URL after a successful deployment.

## Hardware
The API accepts readings at `POST /api/hardware/ingest`. Set `ESP32_INGEST_KEY` to protect ingestion. ESP32 firmware starter files are in `firmware/esp32_syntrace/`; verify pins, sensor calibration, and hardware wiring before use.

## Limitations
- Sample readings are simulated until real hardware is connected.
- SQLite is intended for a prototype/small demo, not multi-instance high availability.
- Hardware firmware has not been verified on a physical board.
