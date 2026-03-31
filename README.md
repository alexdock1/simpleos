  
<p align="center">
  <img src="https://2282322751-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-Lk1MmQJJu6Qk4vXCaBq%2F-Lo6NFtXvKVT-irHNicI%2F-Lo6PYpymqMErjLtTelq%2Fimage.png?alt=media&token=546620bd-8ee0-43f3-8048-ebf0b8a6c95c" alt="SimpleOS desktop wallet" width="860" />
</p>

# SimpleOS Wallet 

<p align="center">
  <img src="https://img.shields.io/badge/Desktop-Electron-313244?logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/badge/Frontend-Angular%209-DD0031?logo=angular&logoColor=white" alt="Angular 9" />
  <img src="https://img.shields.io/badge/Language-TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-111111" alt="Platforms" />
  <img src="https://img.shields.io/badge/Network-EOSIO-0F6FFF" alt="EOSIO" />
</p>

Desktop wallet for EOSIO networks.

SimpleOS combines wallet access, desktop runtime, network configuration, and application packaging in one codebase. The interface runs as an Angular application, the desktop layer is handled by Electron, and the project is packaged for macOS, Windows, and Linux.

## Structure

- `src/` — application interface
- `index.js` — desktop entry point
- `electron_modules/` — Electron-side modules
- `configurations/` — network and build configuration
- `package.json` / `angular.json` — scripts and project setup

## Development

```bash
git clone https://github.com/alexdock1/simpleos.git
cd simpleos
npm install
npm run electron:start
```

The Angular dev server runs on `http://localhost:7777`, then Electron loads the app in desktop mode.

## Build

```bash
npm run build:prod
npm run dist
```

Platform targets:

```bash
npm run build:mac
npm run build:win
npm run build:linux
```

Build output is written to `dist/`.
