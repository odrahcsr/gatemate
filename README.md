# GateMate
GateMate is built for the ground up to assist your daily Airport needs. Get real-time flight updates including gate information, status and baggage claim information. Get reminded when you should go to your gate, get ready or board your flight!

## How to try the demo?

1. Open `GateMate.xcodeproj` in Xcode 27.3.
2. Upload `QR.png` to the device in device hub.
3. Click on **Upload Boarding Pass** and select the QR code.

## Live flights

With Node.js 24 installed and API credentials already configured in `Backend/.env`, run these commands from the project folder.

```sh
cd Backend
node --env-file=.env server.mjs
```

Keep Terminal open while using the app.
