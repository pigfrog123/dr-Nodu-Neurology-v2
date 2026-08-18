# Dr.Nodu fixed v2

- Removed runtime dependency on `firebase-applet-config.json` because AI Studio showed **Failed to download file** for that file after import. Firebase client config now lives in `src/firebase.ts`.
- Removed `bun.lock`; AI Studio/Vite can resolve dependencies from `package.json`.
- Made **Đăng nhập & Đồng bộ** a visible, high-z-index, pointer-enabled button.
- Added a visible unauthenticated sync banner.
- Raised the auth modal above other overlays.
- Added persistent Firebase auth and a redirect fallback for iOS/PWA when popup login is blocked.
- Keeps the previous DOCX sync, Firestore realtime sync, deletion and viewer fixes.
