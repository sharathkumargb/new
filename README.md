# MediSure — Medicine Expiry Manager

A responsive, GitHub Pages-ready medicine expiry tracker built with HTML, CSS and vanilla JavaScript.

## Features
- Responsive dashboard, medicine cabinet, reminder centre and preferences.
- Add, edit, delete, search and filter medicine records.
- Camera capture and image upload for label reading using Tesseract.js OCR.
- Best-effort expiry-date extraction from common printed date formats.
- Browser notifications and a generated sound alert while the app is open.
- Configurable reminder window (7–90 days).
- CSV export, local browser storage and installable PWA shell.

## Run locally
Because camera access requires a secure context, use localhost rather than opening `index.html` directly:
```bash
python -m http.server 8000
```
Open `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `medisure-expiry-reminder`).
2. Upload all files in this project to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published Pages URL over HTTPS. Allow camera and notification permissions when prompted.

## Important technical notes
- OCR is a helper, not a medical-grade verification system. It can misread dates and may confuse manufacturing dates with expiry dates. Always verify the extracted medicine name and expiry date against the physical package before saving.
- Most retail medicine barcodes do not encode expiry dates. This project uses camera image OCR for the printed label; native BarcodeDetector support is browser-dependent and not used as a source of expiry data.
- Browser notifications and sound checks run while the app is open. A static GitHub Pages site cannot reliably wake itself to send scheduled notifications after the browser/app is closed. True background reminders require a backend/push service and a subscribed service worker.
- Data is stored in localStorage on the current browser/device. It is not synced across devices and may be removed if browser data is cleared. Export CSV backups regularly.
- The app does not identify drug interactions, recommend doses, or replace pharmacist/clinician advice.

## Technology
HTML5 · CSS3 · JavaScript · Web Notifications API · MediaDevices camera API · Tesseract.js OCR · localStorage · Service Worker · Web App Manifest
