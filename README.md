# Scanit

Native, driverless macOS companion app for the **Epson ES-50** portable scanner (macOS 26+, Apple Silicon).

## Download

Download the latest release zip from the **[Latest Release](https://github.com/jonathansnow/scanit-releases/releases/latest)** page.

## First-time install

1. Unzip `Scanit-*.zip` and drag **Scanit.app** into your **Applications** folder.
2. Open **Scanit**. Because it isn't notarized with a paid Apple Developer ID, macOS will show a security prompt on first launch:
   - Click **Done**.
   - Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Scanit.
3. Plug in your Epson ES-50 via USB — no Epson drivers or software required. Press the scanner's physical button to scan.

## Automatic updates

Future updates download and verify automatically inside Scanit via **Scanit → Check for Updates…** (signed with Ed25519).
