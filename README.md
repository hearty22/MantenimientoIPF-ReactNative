<div align="center">

# Mantenimiento IPF

**Report building issues from your phone, attach evidence and get notified when they are fixed — with minimal, just-in-time permissions.**

[![Expo](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)](package.json)
[![React Native](https://img.shields.io/badge/React%20Native-0.86-61dafb?logo=react&logoColor=black)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6?logo=typescript&logoColor=white)](tsconfig.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

A universal Expo app (Android, iOS, web) built with **Expo Router** and TypeScript for Instituto Politécnico Formosa. Staff and students report broken lights, leaking taps or faulty projectors, attach a classroom QR, a photo, a location or a voice note, and receive a notice when the issue is resolved.

> Mobile Permissions — Practical Assignment N° 3 (Expo SDK 57, React Native 0.86).

## What it does

- **Create a report** with classroom (QR scan or manual), photo (camera or system picker), location (foreground GPS or manual sector), and voice description.
- **Reports list and detail** with status and a **Simulate resolution** action that triggers a notification.
- **Permission panel** showing the live state of each permission (`cargando`, `concedido`, `preguntable`, `bloqueado`) and refreshing when returning from system Settings.
- **Notification settings** with an Android channel created before the permission prompt.
- **In-app inbox** (`/avisos`) as a fallback when notifications are denied.

## Permissions

| Resource | Module | When it is requested | If denied |
| --- | --- | --- | --- |
| Camera | `expo-camera` | When tapping **Scan QR** or **Take photo** | Type the classroom manually; system picker still works |
| Location (foreground) | `expo-location` | When tapping **Use my current location** | Pick a sector manually |
| Notifications | `expo-notifications` | When enabling the switch in `/ajustes-app` | In-app inbox at `/avisos` |
| Microphone | `expo-audio` | When tapping **Record description** | Type the description manually |
| Gallery | None | Never requested: uses the system picker | — |

Extra permissions added transitively (`READ/WRITE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`) are explicitly blocked via `android.blockedPermissions`. Purpose strings for iOS are declared through Expo config plugins; `expo-permissions` is not used.

## Screens and routes

```text
src/app/
├── _layout.tsx                 root Stack + ReportesProvider + notification handler
├── (tabs)/
│   ├── _layout.tsx             tabs: Reports / Notices / Permissions
│   ├── index.tsx               reports list + "New report"
│   ├── avisos.tsx              in-app notice inbox
│   └── permisos.tsx            live permission status panel
├── reporte/
│   ├── nuevo.tsx               report form (classroom, photo, voice, sector, location)
│   ├── escanear.tsx            camera QR scanner with 4 states
│   ├── foto.tsx                take photo or pick from system picker
│   ├── ubicacion.tsx           foreground location or manual sector
│   ├── voz.tsx                 voice note (expo-audio)
│   └── [id].tsx                detail + "Simulate resolution"
├── permisos/[recurso].tsx      pre-permission modal: benefit + Continue / Open Settings
└── ajustes-app.tsx             notifications switch (creates channel first)
```

The unified `usePermiso(recurso)` hook exposes `estado`, `pedir()` and `abrirAjustes()`, and refreshes on `AppState` changes.

## Run locally

```bash
pnpm install
pnpm start            # Expo dev server
pnpm android          # development build on Android
pnpm ios              # development build on iOS
pnpm web              # web preview
```

Checks:

```bash
pnpm lint
pnpm exec tsc --noEmit
```

Purpose strings and `blockedPermissions` are applied in a development build (`pnpm expo run:android` or EAS), not in Expo Go. `pnpm expo prebuild --clean` regenerates native folders for auditing; they are gitignored.

## Project structure

```text
src/app/          file-based routes and layouts
src/components/   shared UI components
src/hooks/        usePermiso and domain hooks
src/lib/          storage, notifications, permissions and helpers
assets/images/    app icons and splash assets
```

## Documentation

- [tp-permisos.md](tp-permisos.md) — assignment statement.
- [RESPUESTAS.md](RESPUESTAS.md) — design answers and permission audit (Spanish).
- [PLAN.md](PLAN.md) — implementation plan.

## License

MIT
