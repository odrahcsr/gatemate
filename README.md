# GateMate
GateMate is built for the ground up to assist your daily Airport needs. Get real-time flight updates including gate information, status and baggage claim information. Get reminded when you should go to your gate, get ready or board your flight!

## How to try the demo?

1. Open `GateMate.xcodeproj` in Xcode 27.3.
2. Upload `QR.png` to the device in device hub.
3. Click on **Upload Boarding Pass** and select the QR code.

## Live flights

With Node.js 24 installed, run these commands from the project folder.

```sh
cd Backend
cp -n .env.example .env
open -e .env
```

Set `AERODATABOX_KEY` in `.env`. Optionally add `FR24_TOKEN` for aircraft tracking. Save the file, then start the server in the same Terminal window.

```sh
node --env-file=.env server.mjs
```

Leave Terminal open while using the app. Keep `.env` out of GitHub.
