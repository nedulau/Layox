# Layox

A local-first, privacy-focused photo album creator. No cloud, no server — everything stays on your device.

> **Full feature overview -> [FEATURES.md](FEATURES.md)**

## Highlights

- **Multi-page projects** with cover pages and chapter structure
- **Flexible layouts** (14 templates) plus free arrangement mode
- **In-slot image editing** with pan, zoom, and free crop
- **Inline text editing** directly on the canvas
- **Export to PDF, PNG, and JPEG**
- **Undo / redo** with history
- **Local and offline-first**: no cloud dependency, `.layox` file format
- **Installable PWA** with full editing on desktop and tablets from 768 px
- **No telemetry or analytics**: project data and recovery snapshots stay local

See the [support matrix](SUPPORT.md) for the exact platform scope. Smartphones can open projects and access recovery, but editing requires a tablet or desktop.

## Tech Stack

- **Vite** + **React** + **TypeScript**
- **react-konva** – Canvas rendering
- **zustand** – State management
- **Tailwind CSS** – UI styling
- **jszip** / **file-saver** / **jspdf** – File handling & export
- **vite-plugin-pwa** – Progressive Web App (Service Worker, Manifest)
- **vitest** + **@testing-library/react** – Tests

## Getting Started

```bash
nvm install
nvm use
npm ci
npm run dev
```

Development and release builds use Node.js 24.22.3 Maintenance LTS (`nvm install && nvm use`); CI reads the same `.nvmrc` pin. The supported range is Node.js >=24.22.3 and <25, requiring the November 2026 security fixes and satisfying jsdom. Node.js 24 receives maintenance support until April 30, 2028. Node.js 26 is Active LTS but remains outside this project’s tested range.

The dependency baseline uses Electron 44.12.2 (bundling Node.js 24.23.0), electron-builder 26.18.0 with `@electron/asar` 4.3.2, Konva 10.9.1 / react-konva 19.3.2, Vite 8.3.5 and matching Vitest / coverage 5.0.5. Release deployment pins Vercel CLI 65.9.0. TypeScript stays on 5.9 because the current typescript-eslint release does not support TypeScript 7.

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Run Modes

### Development

```bash
npm run dev
```

Starts the Vite dev server with HMR at `http://localhost:5173`. No service worker, no PWA caching.

### Production build and local preview

```bash
npm run build
npm run preview -- --host
```

Builds the optimized production app into `dist/` (including service worker and web app manifest) and starts a local preview server. With `--host`, other devices in your network can access it.

### Linux desktop bootstrap (Electron)

Electron 44 installs its runtime binary explicitly through `npm run electron:install`. Desktop start, desktop E2E and AppImage scripts invoke this cached installer automatically; `npm ci` alone installs the JavaScript package.

Start renderer and desktop shell in two terminals:

```bash
npm run electron:dev:renderer
npm run electron:dev:desktop
```

Run desktop shell against production build:

```bash
npm run build:electron:renderer
npm run electron:start
```

Build a distributable Linux AppImage:

```bash
npm run electron:build:appimage
```

The artifact is written to `dist-electron/`.
Automated CI build is defined in `.github/workflows/appimage.yml`.

### Experimental mobile bridge (Capacitor)

The app now auto-installs a default Capacitor bridge at startup when running in a native Capacitor runtime. The default bridge currently provides:

- file open via native FilePicker when available (with input fallback)
- file open from known path via Filesystem plugin when available
- file save/save-as via Filesystem plugin when available (save-as can trigger native share)
- storage bridge based on localStorage-compatible behavior

This keeps the same Port contract active while native plugin wiring is added incrementally. Capacitor is experimental and is not a release-gated platform.

### Install as PWA

1. Deploy the production build to a host (for example Vercel, Netlify, Cloudflare Pages). **HTTPS is required** for PWA.
2. Open the app URL in the browser.
3. **iOS (Safari):** Share -> Add to Home Screen
4. **Android (Chrome):** Menu -> Install app
5. **Desktop (Chrome/Edge):** use the install icon in the address bar

An available PWA update is shown in the app. Layox never reloads automatically; while a project has unsaved changes, applying the update is disabled.

### Share in local network (without hosting)

```bash
npm run dev -- --host
```

Vite prints a network URL (for example `http://192.168.1.X:5173`) that devices in the same LAN can open.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run dev -- --host` | Expose dev server to local network |
| `npm run build` | Type-check and production build (including PWA) |
| `npm run build:electron:renderer` | Type-check and build renderer for local Electron/appimage (`file://` safe assets) |
| `npm run preview` | Preview production build locally |
| `npm run preview -- --host` | Expose preview server to local network |
| `npm test` | Run tests (watch mode) |
| `npm run test:run` | Run tests once |
| `npm run test:coverage` | Run tests with enforced core coverage gates |
| `npm run test:ui:coverage` | Run component/hook tests with a ratcheted UI coverage baseline |
| `npm run test:e2e` | Build and run Chromium end-to-end tests |
| `npm run test:e2e:electron` | Build and run Electron end-to-end tests |
| `npm run check` | Lint, coverage tests, web build, and Electron renderer build |
| `npm run audit:ci` | Fail for high or critical dependency advisories |
| `npm run electron:install` | Download and verify the Electron runtime binary |
| `npm run electron:start` | Start Electron shell against built app |
| `npm run electron:dev:renderer` | Start renderer dev server for Electron |
| `npm run electron:dev:desktop` | Start Electron shell against renderer dev server |
| `npm run electron:build:appimage` | Build Linux AppImage artifact into `dist-electron/` |

## Project Structure

```
src/
├── components/
│   ├── canvas/          # Canvas editor and project-scoped image cache
│   ├── common/          # Accessible dialogs and shared UI helpers
│   ├── editor/          # Editor menus and asset library
│   ├── StartScreen.tsx  # Start screen with recent projects and recovery
│   ├── LayoutPicker.tsx # Layout selection dropdown
│   └── CropModal.tsx    # Free crop modal (4 sides + corners)
├── domain/              # Defaults, schema migration, pure project operations
├── hooks/               # Auto-save and responsive behavior
├── infra/               # Web, Electron and experimental Capacitor adapters
├── services/            # Save coordination
├── store/               # Zustand state adapter
├── types/               # TypeScript interfaces
├── utils/
│   ├── projectArchive.ts # Validated .layox archive codec
│   ├── recoveryRepository.ts # IndexedDB recovery snapshots and assets
│   ├── layouts.ts       # 14 layout templates + computation
│   └── exportProject.ts # PDF / PNG / JPEG / ZIP export orchestration
├── App.tsx
└── main.tsx
```

## File Format

Projects are saved as versioned `.layox` files: a ZIP container holding `project.json` and an `assets/` folder. Format 1.2 is written today; unversioned, 1.0 and 1.1 projects are migrated on load. Newer unknown versions, invalid values, missing assets and oversized/corrupt archives are rejected without replacing the open project. Switching a page to a layout with fewer slots trims out-of-range slot assignments (while keeping their images in the asset library) so saved archives remain schema-valid, and switching to free mode positions converted slot images using the page's effective layout padding and gap defaults.

## Persistence and recovery

- `Ctrl+S` overwrites an already opened or saved desktop/file-handle project; `Ctrl+Shift+S` always chooses a new destination.
- New projects are never forced into a save dialog by auto-save.
- Auto-save creates complete IndexedDB recovery snapshots, including referenced image blobs, and also updates an existing project file when possible.
- Up to twelve snapshots per project are retained with deduplicated assets and quota-aware pruning.
- Closing or reloading warns only when content is genuinely unsaved. New, Open (including `Ctrl+O`) and returning home use a shared Save / Discard / Cancel dialog. Cancelled or failed saves keep the current project; edits made during saving require another save before continuing.
- Each loaded, new or recovered project starts a separate session with empty undo/redo history and cleared selection. A late save from an earlier session cannot change the active project’s file destination, saved status or save error, including when reopening the same album.
- Opening files and restoring recovery points apply only the latest request while the original session and content revision are unchanged. Late image imports and import batches cannot modify another project session. Restoring from the editor uses the same Save / Discard / Cancel protection as New and Open; recovery starts a new session and does not preserve the previous undo history.

## Release quality gates

The release workflow pins verified commits of github-script 9.0.0 and action-gh-release 3.0.3; setup-node 7.1.0 and upload-artifact 7.0.2 are pinned consistently across workflows. Vercel CLI 65.9.0 retains the existing `pull --environment=production`, `build --prod` and `deploy --prebuilt --prod` commands. CLI compatibility was checked without creating a deployment.

The PWA build uses vite-plugin-pwa 2.0.0 with the existing prompt-based update flow. Its optional assets-generator peer supports version 2; Layox uses committed icons and does not require that generator.

Pull requests, `main`, and releases use the same lint, coverage, build, audit, browser E2E and Electron E2E checks. Linux AppImages are built only after the quality job succeeds and are smoke-tested under Xvfb. The supported beta release baseline is `0.1.0-beta.1`.

The lockfile, `.nvmrc` pin and scoped npm overrides include the runtime and dependency security fixes reviewed on 2026-11-02, 2026-11-20 and 2026-12-12. Run `npm ci` to use these versions and `npm run audit:ci` to check current advisories. See [SECURITY.md](SECURITY.md) for the affected dependency paths and compatibility checks (the temporary local `deepmerge` vendor override was removed after `GHSA-gcqx-w48m-w2h4` was withdrawn on 2026-11-16). Note that the high-severity CI gate does not imply that lower-severity advisories are absent.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Page format and print resolution

Choose **Layout → Page format** to set Classic (4:3), A4 landscape, A4 portrait, or square (21 × 21 cm) for the entire album. Slots reflow to the new size. Free elements move proportionally; photos retain their aspect ratio. The change supports undo. Older projects keep the classic 1200 × 900 canvas and its A4 landscape PDF margins. New formats fill their matching PDF page without extra margins.

The export dialog offers 150, 300 and 600 DPI for PDF, PNG, JPEG and image ZIPs and displays the resulting pixel dimensions. Compression controls encoding quality independently of the chosen resolution. Resolution warnings use the chosen DPI. Increasing DPI cannot restore detail missing from an original photo. Format 1.2 stores the selected page format; previous Layox versions reject these files.
