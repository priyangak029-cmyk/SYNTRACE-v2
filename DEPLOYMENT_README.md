# SYNTRACE v2.0 — Deployment notes

This is a full-stack Node service, not a static-only website upload. The host must install dependencies, build the Vite frontend, and run the Express server.

## Render
1. Connect this GitHub repository in Render.
2. Create a Blueprint from the repository; Render reads `render.yaml`.
3. The Blueprint uses Node 22.16, builds with npm, starts the Express server, checks `/api/health`, and mounts a persistent disk for SQLite.
4. Render assigns the HTTPS URL after deployment succeeds.

The configured persistent disk uses Render's paid Starter plan. No public URL exists until a host deploys the source successfully.

## Verification
This source has not yet been built or tested in the target hosting environment. Check the Render build log and `/api/health` before relying on it. Demo sensor values are simulated until real hardware is connected. This is not certified industrial safety equipment.
