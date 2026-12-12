# Dependency security maintenance

## Dependency security updates (2026-12-12)

The project review on **2026-12-12** updated the shipped desktop runtime and all
dependencies with open npm advisories. `npm audit` reported 26 affected package
entries before the change (1 critical, 3 high, 1 moderate, 21 low, including
parent packages) and none afterwards.

| Component | Dependency path and remedy | Advisories |
| --- | --- | --- |
| Electron | Shipped desktop runtime: 44.11.5 → 44.12.2, retaining the supported major line. Bundles Node.js 24.23.0 and includes backported ANGLE, Chromium, Dawn, ICU, LevelDB, libvpx, Skia and V8 fixes. | [v44.12.0](https://github.com/electron/electron/releases/tag/v44.12.0)–[v44.12.2](https://github.com/electron/electron/releases/tag/v44.12.2) |
| DOMPurify | jsPDF's optional runtime dependency: override 3.4.18 → 3.5.1. | [GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j) |
| cross-spawn | Development tooling (`cross-env`, `eslint`, `electron-builder`): lockfile 7.0.6 → 7.1.2 within the declared ranges; no override needed. | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh), [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) |
| tar, node-gyp | Packaging tooling (`app-builder-lib`, `node-gyp`): overrides `tar` 7.5.22 → 8.1.7 and `node-gyp` 12.4.0 → 13.2.0. See the compatibility note below. | 23 advisories, for example [GHSA-7c32-79xj-j3jp](https://github.com/advisories/GHSA-7c32-79xj-j3jp) (fixed in 8.0.2) and [GHSA-ph3c-p786-j4rp](https://github.com/advisories/GHSA-ph3c-p786-j4rp) |
| terser | Build dependency of Vite and the PWA plugin: lockfile 5.51.2 → 5.51.4. | [GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) |
| minimatch | Build and lint dependency: override 11.0.9 → 11.0.12. | [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w) |

### Compatibility of the tar 8 override

Most `tar` advisories have no fix on the 7.x line, while `electron-builder`
26.18 still declares `tar` ^7.5.7. `tar` 8 removes callbacks, Node.js streams and
the `sync` option. `app-builder-lib` only uses the promise forms of
`extract({ file, cwd, strip })` and `create({ file, … })`, which remain
available. `node-gyp` 12 pipes its header download into `tar.extract()` and fails
with `tar` 8, so `node-gyp` is overridden to 13.2.0, which supports `tar` ^8.0.2.
The two overrides must be changed together. The `undici@^6` override was removed
because `node-gyp` 12 was its only consumer.

The following checks were run for this combination:

- AppImage build with empty Electron and electron-builder caches, so that the
  downloaded tool archives were extracted with `tar` 8, and a startup check of
  the result.
- A `tar.gz` target build, which covers `tar.create()`.
- A native Node-API addon rebuilt with `@electron/rebuild` for Electron 44.12.2,
  including a fresh header download, and loaded in Electron. Layox itself has no
  native modules.

Remove both overrides once `electron-builder` and `@electron/rebuild` depend on
fixed versions themselves.

## Runtime and dependency security updates (2026-11-20)

The project health review on **2026-11-20** added the following runtime and
dependency security updates:

| Finding | Component / dependency path and remedy | Advisory examples |
| --- | --- | --- |
| SEC-01 / DEP-01 | Runtime & shipped desktop shell: Node.js 24.22.2 → 24.22.3 (`engines.node >=24.22.3 <25`) and Electron 44.10.1 → 44.11.5 (bundles Node.js 24.22.3, revokes `eMudhra` RSA intermediates, and includes Chromium/V8/Skia/PDFium backports). | [Node.js v24.22.3](https://github.com/nodejs/node/releases/tag/v24.22.3) (`CVE-2026-123863`–`CVE-2026-123877`, `CVE-2026-126051`), [Electron v44.11.2](https://github.com/electron/electron/releases/tag/v44.11.2)–[v44.11.5](https://github.com/electron/electron/releases/tag/v44.11.5) |
| SEC-02 / DEP-02 | Dev/build/test HTTP client: version-scoped `undici` overrides updated to 7.30.2 (`@electron/get`) and 8.13.1 (`jsdom`, fix from 8.12.4); `undici@^6` remains on latest 6.29.1 (`node-gyp`). | [GHSA-mqg3-3v4r-cm32](https://github.com/nodejs/undici/security/advisories/GHSA-mqg3-3v4r-cm32), [GHSA-7xg3-fphp-28hg](https://github.com/nodejs/undici/security/advisories/GHSA-7xg3-fphp-28hg), [GHSA-5rm8-gv32-r954](https://github.com/nodejs/undici/security/advisories/GHSA-5rm8-gv32-r954), [GHSA-9v6h-8rgp-m69f](https://github.com/nodejs/undici/security/advisories/GHSA-9v6h-8rgp-m69f), [GHSA-3g9m-rv3r-w5w2](https://github.com/nodejs/undici/security/advisories/GHSA-3g9m-rv3r-w5w2), [GHSA-r4pc-4jcp-7pqc](https://github.com/nodejs/undici/security/advisories/GHSA-r4pc-4jcp-7pqc) |
| SEC-05 / DEP-02 | jsPDF's optional runtime DOMPurify dependency: override 3.4.17 → 3.4.18 (compatible routine override patches also updated `@electron/asar` 4.3.2, `glob` 14.0.6, `minimatch` 11.0.9, `rimraf` 6.1.4, `source-map-js` 1.2.4). | [GHSA-qm7q-q8h9-jg8q](https://github.com/cure53/DOMPurify/security/advisories/GHSA-qm7q-q8h9-jg8q) |

## Application security hardening (2026-11-20)

In addition to the runtime and dependency updates above, the 2026-11-20 review
hardened two local trust boundaries:

- **SEC-03 (`.layox` archive decompression limits):** `src/utils/projectArchive.ts`
  now streams `project.json` and every `assets/*` entry via JSZip
  `internalStream('uint8array')`, enforcing per-entry byte limits, cumulative
  uncompressed asset budgets (512 MiB), and compression-ratio limits (including
  on `project.json`) against actual decompressed bytes rather than trusting ZIP
  Central Directory headers alone. Asset paths in both schema validation and
  archive handling also reject backslashes, empty segments, and control
  characters.
- **SEC-04 (Electron IPC path boundaries & storage isolation):**
  `electron/main/index.mjs` and `electron/main/security.mjs` restrict
  `layox:open-project-from-path` and in-place `layox:save-project` overwrites to
  paths authorized by native dialogs in the current session or loaded from
  persisted `layox_recentProjects` at startup, reject unauthorized paths in
  renderer `layox_recentProjects` writes, reject symbolic links on read and
  overwrite (`lstat` + `O_NOFOLLOW`), enforce pure `.layox` basenames for save
  payloads, and isolate the settings cache via `Object.create(null)` while
  blocking prototype keys.

## Dependency security review (2026-11-02)

The project health review on **2026-11-02** identified the following dependency
issues. The remediation changes package versions and build tooling; project file
schema and archive validation (TD-03) are outside this change.

| Finding | Dependency path and remedy | Advisory examples |
| --- | --- | --- |
| SEC-01 | Development server: Vite 8.3.2 → 8.3.5, including its updated editor launcher. | [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm), [GHSA-rq7h-c2jc-7f22](https://github.com/advisories/GHSA-rq7h-c2jc-7f22) |
| SEC-02 | Shipped desktop runtime: Electron 44.5.1 → 44.10.1, retaining the supported major line. | [GHSA-jr5w-w6x2-84p9](https://github.com/advisories/GHSA-jr5w-w6x2-84p9) |
| SEC-03 | jsPDF's optional runtime DOMPurify dependency: override 3.4.17. | [GHSA-cg2g-xh64-v4q7](https://github.com/advisories/GHSA-cg2g-xh64-v4q7), [GHSA-mrv2-3pqr-j5jr](https://github.com/advisories/GHSA-mrv2-3pqr-j5jr) |
| SEC-04 | Test environment jsdom 30.1.3; version-scoped undici overrides retain each consumer's major (6.29.1 for node-gyp, 7.30.1 for Electron download tooling, 8.12.3 for jsdom); source-map-js 1.2.2 for Tailwind/PostCSS; Zod 4.6.7 for React Hooks linting. | [GHSA-2m5v-pch6-74hx](https://github.com/advisories/GHSA-2m5v-pch6-74hx), [GHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q), [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) |
| SEC-05 | Build/lint dependencies: fast-uri 3.1.9, glob 14.0.3, minimatch 11.0.3, serialize-javascript 7.1.4; upstream `deepmerge` 4.3.1 restored after `GHSA-gcqx-w48m-w2h4` withdrawal. | [GHSA-w74x-v6f9-j3xg](https://github.com/advisories/GHSA-w74x-v6f9-j3xg), [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249), [GHSA-m5mm-p8h7-m29v](https://github.com/advisories/GHSA-m5mm-p8h7-m29v), [GHSA-gcqx-w48m-w2h4](https://github.com/advisories/GHSA-gcqx-w48m-w2h4) |

The original npm audit reported 34 affected package entries, including parent
packages affected through their dependencies; these are not 34 independent
vulnerabilities. Overrides apply at installation time, without `--force`,
`--legacy-peer-deps` or advisory exclusions. Glob and minimatch cross major
versions because their fixes are unavailable on the old lines. Lint, coverage,
web/PWA builds, browser and Electron E2E, and a real Linux AppImage build and
startup check must pass when changing these overrides.

## Withdrawn deepmerge advisory (2026-11-16)

[GHSA-gcqx-w48m-w2h4 / CVE-2026-93753](https://github.com/advisories/GHSA-gcqx-w48m-w2h4)
was officially withdrawn on **2026-11-16** (*"This advisory has been withdrawn
because it does not describe a security vulnerability"*). The temporary local
`vendor/deepmerge` package, its npm override, its ESLint exclusion, and its
dedicated patch regression test have therefore been removed, restoring the
upstream `deepmerge` 4.3.1 registry package under standard `npm audit` tracking.

## Scope and continuing checks

The Vite advisories concern development server exposure, including documented
`--host` use. DOMPurify's vulnerable HTML modes were not found in Layox's PDF
export, which uses `addImage`. No application TLS connection using Electron's
affected certificate trust was found. Updating these components removes the
affected versions without asserting that these paths were exploitable in Layox.
Toolchain findings affect development, installation, testing or packaging and
are not automatically application runtime vulnerabilities.

Use `npm ci`, `npm run check`, `npm run audit:ci`, and the documented E2E and
packaging commands for ongoing maintenance. Use `npm audit --audit-level=low`
when checking all reported severities. A clean scan is a point-in-time registry
result, not proof that the application has no security weaknesses. No active
scan of a deployed system is part of these checks.
