# Mobile Apps (iOS & Android)

Bindarr offers native mobile applications for iOS and Android, wrapping the full web application in [Capacitor](https://capacitorjs.com/).

---

## Features on Mobile

- **Instant Hardware Camera Scanning**: High-framerate camera feed with real-time card corner tracking.
- **Native Network Routing**: Uses `CapacitorHttp` to route API requests directly through native device networking, sidestepping WebView CORS restrictions.
- **Touch-Optimized Binder Arrangement**: Tap-to-file arrange mode specifically designed for small screens and swipe gestures.
- **Offline Server URL Persistence**: Remembers your self-hosted instance address securely.
- **No server needed**: choose **This device** at sign-in and the app runs Bindarr on the phone itself, with the collection in a database on the phone.

---

## Installing the Mobile Apps

### Android Installation

1. Go to the **[Latest GitHub Releases](https://github.com/thenotoriousJeremy/bindarr/releases)** on your Android device.
2. Download `Bindarr-Android.apk`.
3. Open the APK file and tap **Install** (enable *"Install unknown apps"* for your browser if prompted).
4. Launch Bindarr from your app drawer.

*(For automated updates, Android builds are also published to the Google Play Internal Track).*

---

### iOS Installation

Due to Apple App Store restrictions on self-hosted servers, iOS builds are distributed via **Apple TestFlight**:

1. Install the free **[Apple TestFlight App](https://apps.apple.com/app/testflight/id899247664)** from the App Store.
2. Accept the Bindarr TestFlight invitation link from the repository releases page.
3. Tap **Install** within TestFlight.

---

## Connecting to Your Server

When you open the native mobile app for the first time:

1. You will be prompted with the **Server Connection** screen.
2. Enter your instance URL:
   - **Public Domain**: `https://cards.yourdomain.com`
   - **Local LAN**: `https://bindarr.home.example.com`, a hostname with a certificate the phone trusts (see below)
3. Tap **Connect**.
4. Log in with your standard Bindarr user account.

> **Changing the Server URL**: You can change your server URL at any time by tapping **Change Server** at the bottom of the login screen or under **Settings**.

### HTTPS and the server's certificate

The apps only connect over HTTPS (Android refuses plain `http://`), and unlike a browser they cannot click through a certificate warning. The phone has to trust the server's certificate already:

- **A certificate from a public CA (recommended).** Put a reverse proxy with Let's Encrypt in front of Bindarr (see [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS)), or point `SSL_CERT_PATH` and `SSL_KEY_PATH` at a certificate you already have. This works on the LAN too if the server has a real hostname: a DNS-01 challenge can issue a certificate for a name that only resolves inside your network.
- **Your own CA, installed on the phone.** Issue the server's certificate from a private CA and install the CA certificate on the phone:
  - Android: Settings → Security → Encryption & credentials → Install a certificate → **CA certificate**. The app trusts user-installed CAs.
  - iOS: install the profile, then turn it on under Settings → General → About → **Certificate Trust Settings**.

Bindarr's built-in self-signed certificate (`HTTPS_PORT` set, no `SSL_CERT_PATH`) is meant for a desktop browser's click-through. It is not a CA certificate, only names the addresses the server had when it was made, and is replaced every 397 days, so it is not a supported way to connect the apps. Whatever you use, the server URL you type must be a name or address the certificate covers.

---

## Running on the Phone Only ("This device")

Pick **This device** on the sign-in screen and the app runs Bindarr's own backend on the phone: no server, no account to sign in to. A few things need a server and say so: share links, other accounts and SSO, trades with other members, server backups, contributed card art and binder artwork, and notifications.

- **Scanning** needs a one-time download per game (Add Cards → Scan): about 8 MB of models plus that game's catalog. The catalogs are Bindarr's own, rebuilt every week (Magic about 33 MB, Pokémon about 8 MB, the other games smaller). After that the app checks once a day and downloads only the week's new cards. If Bindarr's catalogs can't be reached, Magic, Pokémon and Yu-Gi-Oh! fall back to the model author's older catalogs. Scanning needs iOS 16.4 or later on an iPhone. The scan data is kept out of your phone's backups, since it can be downloaded again.
- **Prices** refresh while the app is open. Pokémon prices, and every card of Yu-Gi-Oh!, One Piece, Digimon, Flesh and Blood, Star Wars: Unlimited and the Gundam Card Game, come from TCGplayer's catalogue (TCGCSV). The phone syncs it at most once a week to spare your data plan. The first time you turn on one of those games, the download runs in the background, and its cards appear when it finishes.
- **Trades**: deals with people outside Bindarr can be recorded on the phone, and they move the cards in or out of your collection. Trades and gifts between members need a server.
- **Backups**: Settings → Collection Backup & Data → **Export full backup** saves everything through the share sheet, outside deals included. The same file restores on a Bindarr server, which is how a collection moves off the phone.

---

## Building the Mobile Apps Locally

If you wish to compile the native apps yourself using Android Studio or Xcode:

### Prerequisites
- Node.js 22.12+ and npm 10+ (Node 24 is what the release builds use)
- Android Studio (for Android) or macOS with Xcode 15+ (for iOS)

### Build Steps

```bash
# 1. Navigate to the frontend directory
cd frontend

# 2. Install dependencies
npm ci

# 3. Compile the React web application
npm run build

# 4. Sync web assets to native Android and iOS folders
npx cap sync

# 5. Open in Native IDEs:
npx cap open android    # Launches Android Studio
npx cap open ios        # Launches Xcode (macOS only)
```

More detail for developers (device mode internals, native card detection, release automation) is in [MOBILE.md](https://github.com/thenotoriousJeremy/bindarr/blob/main/MOBILE.md).
