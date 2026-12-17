# ARC Capital — Windows Desktop

A Windows desktop edition of ARC Capital, built with Electron. It is a desktop adaptation of the supplied Android project, retaining the ARC Capital identity and the Market, Journal, Study, News, Awards, and Settings areas.

## Build locally

Requirements: Windows 10/11 64-bit and Node.js 20 or newer.

```powershell
npm install
npm start
```

Create the Windows installer:

```powershell
npm run dist
```

The installer is written to `dist/`.

## Build with GitHub Actions

Upload this folder's contents to a GitHub repository (keep `.github/workflows/build-windows.yml`). Push to `main`/`master`, or run **Build ARC Capital Windows** from Actions → Run workflow. Download the `ARC-Capital-Windows-Installer` artifact from the completed workflow run.

## Notes

- Market quotes and candles use Binance public REST endpoints and require an internet connection.
- News is loaded from a public provider; if unavailable, the app displays a fallback notice and research links.
- Journal, study sessions, profile, and preferences are stored locally in Electron's app data via browser local storage. Use Settings → Download backup regularly.
- This desktop adaptation does not bundle Android-only widgets, notifications, or Android background services. It is a separate Windows build, not an APK converted into an EXE.
- Market information is for education/information only and is not investment advice.
