# Progress Log

## 2026-05-07 Web-only trim

- User request: keep only Web version code, delete everything else.
- Removed non-Web code and related assets:
  - `apps/desktop/`
  - `rust/`
  - `docs/`
  - `notes/`
  - `script/`
  - `Cargo.toml`
  - `Cargo.lock`
- Updated root `package.json`:
  - workspace reduced to `apps/web`
  - removed non-Web scripts (`build:tools`, `dev:tools`, `start:tools`, `build:wasm`, `dev:wasm`, `publish:wasm`)
  - kept Web scripts (`dev:web`, `build:web`, `preview:web`, `deploy:web`, lint/format/test)
- Verification:
  - `git status --short` confirms deletions and `package.json` modification.
  - `bun install` verification could not run because `bun` is not installed in current environment.

## 2026-05-07 Install and startup re-check

- Re-ran install/startup verification as requested.
- Found Bun installed by winget but not loaded in current terminal PATH.
- Loaded user PATH for current session, then validated `bun -v` => `1.3.13`.
- First `bun install` failed due tarball integrity check (`mediabunny`, `drizzle-orm`) and hung.
- Cleared Bun cache (`C:\Users\YapingQu\.bun\install\cache`) and retried.
- `bun install` succeeded.
- Started dev server with `bun dev:web` and verified:
  - Next/Turbopack ready on `http://localhost:3000`
  - Health endpoint `http://localhost:3000/api/health` returns `OK`

## 2026-05-07 Web user manual

- User requested a web operation manual.
- Added `OpenCut-Web-操作使用书.md` at repository root.
- Covered setup/startup, runtime UI usage flow, export, project management, and common errors:
  - bun not found
  - next dev lock conflict
  - env validation errors
  - no-admin/no-docker scenario
- Updated bun troubleshooting section to generic commands (removed machine-specific absolute path).
