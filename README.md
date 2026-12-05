# QRVerse

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22978801.svg)](https://doi.org/10.5281/zenodo.22978801)

A cross-platform smart QR platform built with Expo SDK 57 and React Native.

## Screenshots

<p align="center">
  <img src="assets/screenshots/1-home.png" width="250" alt="QRVerse Home" />
  <img src="assets/screenshots/2-create.png" width="250" alt="QRVerse Create QR" />
  <img src="assets/screenshots/3-qr-detail.png" width="250" alt="QRVerse QR Detail" />
</p>

<p align="center">
  <img src="assets/screenshots/4-link-vault.png" width="250" alt="QRVerse Link Vault" />
  <img src="assets/screenshots/5-transfer.png" width="250" alt="QRVerse Transfer" />
  <img src="assets/screenshots/6-settings.png" width="250" alt="QRVerse Settings" />
</p>

## Features

- Smart QR Code Generator
- QR Scanner
- File Upload
- Link Vault
- Supabase Authentication
- AI OCR & Translation
- Offline File Bridge (development)

## Tech Stack

- Expo SDK 57
- React Native
- TypeScript
- Supabase
- GitHub
- Vercel

## Installation

```bash
npm install
npx expo start
```

## Running locally

```bash
npm install
npx expo start --web     # or press a/i for a device or simulator
```

Without Supabase keys the app runs in **local mode**: QR cards, links and translations are stored on the device and no sign-in is required. To enable accounts, cloud sync and file upload, copy `.env.example` to `.env.local`, fill in your Supabase URL and anon key, and apply the SQL files in `supabase/migrations`.

Reading text from images (OCR) and offline transfer need a development build on Android or iOS (`npx expo run:android` / `run:ios`). They are not available in Expo Go or the browser.

## Environment variables

Copy `.env.example` to `.env.local` and set:

| Variable | Purpose |
|---|---|
| `EXPO_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Public anon key. Never put a `service_role` key in the app. |

## Supabase setup

1. Create a Supabase project and fill in `.env.local`.
2. Apply the SQL in `supabase/migrations` in order (`supabase db push`, or paste each file into the SQL editor). The first migration is safe to re-run.
3. This creates the `users`, `qr_cards`, `saved_links`, `transfers`, `translations` and `files` tables with Row Level Security, and a private `user-files` storage bucket (100 MiB limit, MIME allowlist, per-user folder policies).
4. Under Authentication, enable Email. For Google sign-in, enable the Google provider and add the redirect URL for the `qrverse://auth/callback` scheme (and your web URL).

## Build and checks

```bash
npm run type-check   # tsc --noEmit
npm run build        # web export (dist/)
npx expo-doctor      # dependency diagnostics
eas build --profile development --platform android   # native build for OCR and offline transfer
```

## Known limitations

- Nothing in this repository has been run against a live Supabase project or on physical devices. Verify sign-up, upload and transfer flows yourself before release.
- File QR codes contain a 1-hour signed URL. Anyone who scans the QR within that hour can download the file, and the code stops working afterwards.
- QR card options (encryption, password, expiry, one-time scan) are stored as metadata and are not enforced.
- Offline File Bridge sends file bytes as base64 text chunks over Nearby Connections. It is slow for large files, has no integrity check, works only Android-to-Android or iOS-to-iOS, and needs a development build and two physical devices.
- Translation uses the public MyMemory API, which has small free quotas. Use a keyed provider behind a server function for production.
- Meeting host/join has no signaling or media service, and the AI tab is not backed by an AI service.
- No ESLint config or automated tests are included yet.

## Citation

If you use **QRVerse** in research, academic publications, software projects, or presentations, please cite this software using its official Zenodo DOI.

**DOI:** `10.5281/zenodo.22978801`

**Permanent Link:** https://doi.org/10.5281/zenodo.22978801
