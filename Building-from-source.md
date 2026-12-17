<!-- Made from README.md by scripts/build-wiki.mjs. Edit the README, not this page: the next update replaces it. -->

## Building from source

You need Node.js 22 or later and Git. Building the installers for an operating system must be done on that operating system.

```bash
git clone https://github.com/aditya-66s/tally-quizzer.git
```

```bash
cd tally-quizzer
```

```bash
npm ci
```

`npm ci` also runs `electron-builder install-app-deps`, which prepares the native SQLite module for the exact Electron version (better-sqlite3 ships Node-API binaries for each platform and architecture).

```bash
npm run dev
```

```bash
npm run dist
```

`npm run dev` starts Tally with live reloading. `npm run dist` builds the installer for the current operating system into `release/`.

Google Drive sync needs a Google OAuth client. Without one, Tally builds normally and offers only folder sync. To include it, set `TALLY_GOOGLE_CLIENT_ID` and `TALLY_GOOGLE_CLIENT_SECRET` before `npm run build` or `npm run dist`. [docs/google-cloud-setup.md](https://github.com/aditya-66s/tally-quizzer/blob/main/docs/google-cloud-setup.md) shows how to create the client.

### Tests

```bash
npm test
```

```bash
npm run dist:dir
```

```bash
npm run test:e2e
```

`npm test` runs the unit and database tests with Vitest. They run inside Electron's own Node runtime, so the SQLite module is tested under the same ABI the app uses. `npm run test:e2e` drives the **packaged** app (built by `npm run dist:dir`) with Playwright: first run, recovery, importing, taking quizzes, resuming, export, restore, moving data, security settings, and syncing two computers through a folder and through a stand-in for Google Drive. On Linux without a display, prefix it with `xvfb-run -a`. Set `TALLY_SCREENSHOTS=1` to also capture design-review screenshots into `screenshots/`.

### How it's built

- Electron, TypeScript and electron-vite; React with hand-written CSS; SQLite through better-sqlite3 in the main process only.
- The window runs with `contextIsolation`, `sandbox` and no `nodeIntegration`. The renderer can only call a fixed list of typed functions, and the main process validates every request. A strict Content Security Policy applies, navigation and new windows are blocked, and every outbound network request is refused. Files are opened and saved only through the system's own dialogs.
- Fonts (Bricolage Grotesque, Instrument Sans, Spline Sans Mono) and KaTeX are bundled; see [THIRD_PARTY_NOTICES.md](https://github.com/aditya-66s/tally-quizzer/blob/main/THIRD_PARTY_NOTICES.md).
- Releases are built by [GitHub Actions](https://github.com/aditya-66s/tally-quizzer/blob/main/.github/workflows/release.yml) on Windows, macOS (Apple silicon and Intel) and Linux runners, each natively. Every build is checked for the right native binary architecture, macOS builds pass `codesign --verify --deep --strict`, and the end-to-end tests run against each packaged app before anything is published.

See [docs/PLAN.md](https://github.com/aditya-66s/tally-quizzer/blob/main/docs/PLAN.md) for the build plan and design decisions.
