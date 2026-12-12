# HUB-Mobile

[O'zbekcha](README.uz.md)

Mobile viewer for **U-HUB**, a furniture engineering platform. It opens the furniture designed in U-HUB on a phone as an
interactive 3D model, with dimensions, revision and part data, and lets you place it in the room in AR.

- **App:** Expo / React Native (`apps/mobile`). Android test builds ship today; iOS is written but not built yet.
- **3D viewer:** three.js, compiled to a single HTML bundle (`packages/viewer`) used by the app, the browser and U-HUB.
- **Mock API:** a local server that follows the contract, so the app can be developed before the U-HUB backend is ready.

The single source of truth for the data format and API is the contract
[`uhub-mobile/1.10`](docs/contract/uhub-mobile-1.10.md). Its original is U-HUB `docs/mobile/VIEWER-CONTRACT.md`, and this
copy must stay identical to it. Why this is a separate repository: [ADR-M001](docs/adr/ADR-M001-separate-repo.md).

![Design concept](docs/design/mobile-design-concept.png)

_Early design concept (M-A4). Screenshots from a real device will be added to `docs/design/`._

## Features

Only what works in the current Android test build (app 0.1.0, viewer 0.6.2):

- **QR pairing.** The phone scans the "Connect phone" QR from U-HUB desktop. The QR carries the server address and a
  one-time code, and the app receives a device token.
- **Projects.** List with search by number or name, status filter, project page with items, revision and approval status.
- **3D viewer.**
  - Solid, Edges and X-ray modes; front, side, top and isometric views; fit to screen.
  - Carcass, fronts and hardware layers; dimensions; opening (swing) zones.
  - Part card: size, material, edge banding, article.
  - Door, drawer and pantograph (lift) animation, including "Open all". An inner drawer behind a door opens after the door.
- **Label QR scanner.** Scans a part label and selects that exact part in the model, including parts behind a door or
  inside a drawer.
- **Offline.** Opened revisions are cached on the phone (up to 20 revisions or 500 MB, LRU) and open without a network.
- **`.uhub` files.** A file exported from U-HUB opens without a server: in Telegram or a file manager choose
  "Open → U-HUB (test)".
- **AR (Android).** The model is placed on the floor at real scale through WebXR in Chrome. Doors and drawers can be
  opened in AR. AR needs the server over HTTPS and does not work in file mode.
- **Updates.** JavaScript and viewer changes reach installed phones over the air (EAS Update), without a new APK.

Not available yet: an iOS build, Google Play release, and a production HTTPS server (U-HUB DEP-1). Without that server,
pairing and AR work only on the same Wi-Fi network as the server.

## Architecture

```
apps/mobile/              Expo app (Expo Router): pairing, projects, scanner, offline, files, settings
packages/viewer/          three.js viewer → one HTML bundle (WebView in the app, browser, U-HUB share page)
mock/                     mock API server (Fastify) + fixtures (sample GLB, QR labels, .uhub)
tools/sample-glb/         sample GLB / .uhub generator and glTF validator
assets/                   brand kit: logo, app icon, splash, icons, illustrations (single source)
releases/viewer/<ver>/    immutable viewer releases (index.html + manifest.json), vendored by U-HUB
scripts/check-mobile.ps1  gate
docs/                     contract, ADRs, design notes, batch reports, Android install guide
```

How the pieces fit:

- U-HUB exports one GLB per item revision. The app downloads it, caches it by `revision_id` and passes it to the viewer.
  The app does not compute geometry; it only displays it and plays the animation clips.
- The viewer is built here and released to `releases/viewer/<version>/`. The app bundles the same release, and U-HUB
  vendors it for its customer share page (contract, section 8). A released version is never rewritten.
- Architecture decisions:
  - [ADR-M001](docs/adr/ADR-M001-separate-repo.md) — separate repository, the viewer lives here.
  - [ADR-M002](docs/adr/ADR-M002-glb-delivery.md) — GLB delivery and offline cache.
  - [ADR-M003](docs/adr/ADR-M003-in-app-ar.md) — AR.
- How models get from U-HUB to the phone: [HUB-MOBILE-INTEGRATION.md](docs/contract/HUB-MOBILE-INTEGRATION.md).

## Requirements

- Node 24 LTS (`.nvmrc`), npm 11+. Exact ranges are in `package.json` → `engines`.
- Windows with PowerShell 5.1+ for the gate.
- For phone builds: an [expo.dev](https://expo.dev) account (EAS).

## Getting started

```powershell
npm install
npm run fixtures      # sample GLBs and QR label PNGs → mock/fixtures/
npm run mock          # mock API on http://0.0.0.0:8787 (port in mock/.env)
npm run viewer        # viewer dev server: http://localhost:5173
```

Run the app in Expo Go (phone and computer on the same Wi-Fi):

```powershell
cd apps/mobile
npm start
```

Pair with the mock: open `http://<computer IP>:8787/dev/qr` and scan the pairing QR in the app ("QR bilan ulash", connect with QR).
The pairing code is `123456`. AR over HTTPS (Cloudflare tunnel) is described in [mock/README.md](mock/README.md).

Android test build (APK) and over-the-air updates — [docs/INSTALL-ANDROID.md](docs/INSTALL-ANDROID.md):

```powershell
npm run build:android:preview             # new APK (EAS Build) — needed only for native changes
npm run update:preview -- "what changed"  # OTA update to the preview channel
```

Viewer release (bump `VIEWER_VERSION` in `packages/viewer/src/version.ts` first):

```powershell
npm run release:viewer
```

## Gate

Typecheck, lint and formatting, asset checks, all tests (mobile, viewer, mock, generator), GLB generation with the glTF
validator, viewer build, `expo-doctor` and the viewer copy into the app:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-mobile.ps1 -Quiet
```

GitHub runs the same steps on every push to `main` and every pull request (`.github/workflows/ci.yml`), plus
`npm audit --omit=dev --audit-level=high`: a high or critical vulnerability in what the app ships with fails the check.
Packages behind the newest Expo SDK patch are only a warning there (`npx expo install --check`): updating them needs a new APK.

## Documentation

- [Contract `uhub-mobile/1.10`](docs/contract/uhub-mobile-1.10.md) and [integration guide](docs/contract/HUB-MOBILE-INTEGRATION.md)
- [ADRs](docs/adr/)
- [Assets and brand kit](docs/design/ASSETS.md)
- [Android install, OTA, keystore backup](docs/INSTALL-ANDROID.md)
- [Batch reports and status](docs/reports/)

Project documents (contract, reports, batch prompts) are written in Uzbek.
