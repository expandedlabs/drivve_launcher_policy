# Privacy Policy for Drivve Launcher

**Effective date:** December 5, 2026
**Developer:** Expanded Labs 
**Contact:** expandedlabs@gmail.com

Drivve Launcher ("the app") is developed by Expanded Labs ("we", "us"). This policy explains how the app handles data.

## The short version

**Drivve Launcher does not collect, transmit, or share any personal data.** The app has no internet permission — it is technically incapable of sending your data anywhere. Everything the app knows stays on your device.

## Data we do not collect

- We do not collect personal information (name, email, phone number, address).
- We do not collect location data.
- We do not collect usage analytics, crash reports, or diagnostics.
- We do not use advertising, tracking, or profiling SDKs.
- We do not require an account.
- The app contains no networking code and declares no `INTERNET` permission, so none of your data ever leaves your device through the app itself.

## Data stored on your device

The app stores the following information **locally** on your device, in a private app database:

- **Drive session history** — start and end times, duration, whether navigation was active, and the Bluetooth address of the connected car device. This is used solely to show you your own driving history and statistics.
- **Your layout and settings** — grid pages, app shortcuts, widget configuration, theme, clock format, floating icon position, and the list of Bluetooth devices you selected for automatic session tracking.

You can delete this data at any time by clearing session history in the app settings, or by uninstalling the app.

## Backup

The app supports two backup mechanisms, both fully under your control:

1. **In-app backup/restore** — you may export your layout and settings to a JSON file using Android's file picker, and choose exactly where that file is saved (on-device storage or a cloud provider you select in the picker). Restoring reads a file you pick. We never see these files.
2. **Android system backup** — the app participates in the standard Android backup feature, so your settings and session history may be included in encrypted backups to your Google account. This is governed by [Google's privacy policy](https://policies.google.com/privacy) and your device's backup settings; you can disable it in your device's system settings ("Backup by Google One").

## Permissions

The app requests the following permissions, each used only for the feature described:

| Permission | Purpose |
|---|---|
| Bluetooth (Connect / Scan) | Detect when your selected car device connects or disconnects to start and end drive sessions automatically. |
| Usage access (package usage stats) | Detect whether Google Maps is in the foreground, so drive sessions only start when you are actually navigating. Only the foreground app name is checked; no usage history is read or stored. |
| Notification access | Read notification metadata to provide media playback controls and to confirm active navigation. This data is processed on-device only and is never stored or transmitted. |
| Display over other apps | Show the optional floating quick-access icon. |
| Notifications | Show the ongoing drive timer notification. |
| Package visibility (declared app queries, no permission required) | Populate the app picker so you can add your own app shortcuts to the grid. Android's scoped package-visibility mechanism lets the app see only launchable apps — it never enumerates or stores the full package list. |
| Foreground service (connected device) | Keep the drive timer and Bluetooth session tracking running while the app is in the background. |

All permissions are optional in the sense that the app's core grid launcher works without them; features degrade gracefully until granted.

## Third parties

The app does not include third-party analytics, advertising, or crash-reporting libraries. It does not share data with any third party, because it collects none.

## Children

The app does not collect data from anyone, including children, and contains no content unsuitable for children.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a revised effective date. Material changes will be noted in the app's release notes.

## Contact

Questions about this policy: expandedlabs@gmail.com
