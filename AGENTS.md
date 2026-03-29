# AGENTS.md

## Cursor Cloud specific instructions

### Architecture
This is a full-stack Spring Boot + Vite/React/Three.js application (Artemis Virtual Training Academy — a 3D lunar base simulator). See `README.md` for project layout and quick-start.

### System Dependencies
- **JDK 17+** (Java 21 works fine)
- **Maven** (`mvn`) — not bundled; must be installed via `sudo apt-get install -y maven`
- **Node 18+** and npm — used by the Vite frontend

### Running the Full Stack
1. **Backend:** `mvn -q spring-boot:run` from repo root (port 8099). H2 file DB at `./data/pocdb` is auto-created.
2. **Frontend dev server:** `cd frontend && npm run dev` (port 5173). Proxies `/api`, `/ws`, `/h2-console` to 8099.
3. Alternatively, `./r.sh` starts both services and `./s.sh` stops them.
4. Use `http://localhost:5173` for development (HMR enabled).

### Gotchas
- The `tsc -b` step in `npm run build` has pre-existing TS errors (unused vars, type mismatches in `Scene.ts` and `App.tsx`). The Vite dev server (`npm run dev`) works fine because it uses esbuild and skips type checking.
- The README references `./mvnw` but no Maven wrapper is checked into the repo. Use bare `mvn` instead.
- Spring Boot must be fully started before the frontend dev server can proxy API requests. `./r.sh` handles this ordering with a readiness loop.

### Lint / Test / Build
- **Frontend lint:** No eslint config in the repo; `tsc -b` is the closest check (has pre-existing errors).
- **Frontend build:** `cd frontend && npm run build` (tsc + vite build — currently fails due to TS errors above).
- **Backend compile:** `mvn clean compile`
- **Backend tests:** No test classes exist under `src/test/` yet.
- **Backend run:** `mvn spring-boot:run`
