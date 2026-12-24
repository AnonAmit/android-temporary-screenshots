# Existing Implementations and Prior Art

Research conducted December 2026. The headline finding: **timed screenshot deletion already exists** in third-party apps and partial OEM forms. This proposal argues for native platform support; it does not claim the concept is new.

## Third-party Android apps

### Mark – Auto Screenshot Deleter

- Overlay popup after capture with timer chips and Keep; optional silent auto-delete for every new screenshot (1-day default) and share-and-delete (~1 hour after sharing). Free tier timers 15–45 minutes; premium unlocks hour/day units and custom values. Own recycle bin for recovery.
- Permissions include screenshot-folder picker (SAF), battery-optimization exemption, overlay, notification access, and full image access.
- Limitations: screenshot folder differs by OEM (Pixel `Pictures/Screenshots`, Infinix `DCIM/Screenshots`); on a reviewer's Infinix device the popup never appeared, attributed to aggressive OEM background killing.
- Sources: <https://play.google.com/store/apps/details?id=com.markOne.ss_app>, <https://www.androidpolice.com/mark-android-screenshots-deleter/>

### Pinshot (open source)

- Watches MediaStore for new screenshots, tracks lifecycle in a local Room database, expires via `WorkManager` periodic work, reminder notifications with pin/review actions. Fixed 24-hour default window; pin to keep.
- Expired items move to Android system trash (30-day recovery) using native trash permissions, no root.
- Limitations: only governs screenshots it observes; `WorkManager` timing is inexact; exact permissions/minimum Android version not stated on the project page.
- Source: <https://www.rakhul.me/projects/toys/pinshot>

### Shots

- Floating swipe card after capture (Keep / Delete / Timer / Share & Delete), foreground service, exact alarms, restart on boot. Timers 5 minutes to 24 hours.
- Permanent file-level deletion after a 5-second undo window; no trash.
- Permissions: storage access, overlay, notifications. Depends on its background listener surviving; OEM background-kill behavior undocumented.
- Source: <https://screen-shots.netlify.app/>

### SnapFade (open source, F-Droid/GitHub)

- Closest to the desktop model: screenshots go to clipboard/in-app store instead of the gallery, auto-delete after 1/3/6/12/24 hours unless saved.
- Requires `MANAGE_EXTERNAL_STORAGE` + overlay; sideload-only because that permission will not pass Play Store review. Detection by `RELATIVE_PATH`/filename heuristics across OEMs. Android 11+.
- Sources: <https://github.com/MasterPushers/SnapFade>, <https://www.androidpolice.com/snapfade-screenshots-auto-delete-gallery/>

**Common limitations** (the case for platform support): overlay + storage + notification permissions, battery exemptions, foreground services, OEM background-kill unreliability, folder-path heuristics, Play policy limits on all-files access. A native implementation needs none of these.

## OEM features

- **Samsung One UI — Delete after sharing:** auto-deletes a screenshot shared from the screenshot toolbar (sharing later from Gallery does not trigger it). No timer. Sources conflict on whether deletion is permanent or via trash; unverified. <https://www.howtogeek.com/the-hidden-samsung-galaxy-setting-that-deletes-my-screenshots-and-frees-up-space/>
- **Xiaomi MIUI/HyperOS:** delete-after-sharing attested in MIUI 13 forum reports; HyperOS Gallery offers manual bulk cleanup of screenshots. No timed expiry found.
- **Pixel / Google Photos:** "Archive after 30 days" for screenshots hides them from the main gallery; does not delete; fixed period. Files by Google surfaces old screenshots for manual-confirm cleanup. Pixel Screenshots app does AI organization/reminders, not expiry. <https://blog.google/products-and-platforms/products/photos/google-photos-organization-updates-november-2023/>
- **No OEM timed-expiry screenshot setting was found** on Samsung, Pixel, or Xiaomi.

## Custom ROMs

- **LineageOS** added a manual delete action chip beside the screenshot preview (2023); no timer/expiry. <https://github.com/LineageOS/android_frameworks_base/commit/f02957ae5962966c9e4df466538dc981075b9e32>
- **GrapheneOS** "private screenshots" strips sensitive EXIF metadata; no expiry. <https://grapheneos.org/features>
- No temporary/expiring screenshot feature found in LineageOS, GrapheneOS, PixelExperience, or crDroid. ROMs have converged on manual delete, not timers.

## Other operating systems

Desktop/mobile OSes solve the adjacent problem with **clipboard-first / don't-save-unless-asked**, not expiry timers:

- **iOS:** floating thumbnail; Markup → Copy and Delete or Delete Screenshot; ignoring the thumbnail auto-saves. No timed expiry. <https://support.apple.com/en-ca/guide/iphone/iphc872c0115/ios>
- **Windows Snipping Tool:** always copies to clipboard; auto-save to `Pictures\Screenshots` is optional — off means true clipboard-only capture.
- **macOS:** floating thumbnail before saving; Control-click for Save to Clipboard/Delete; Control + Shift-Cmd-3/4 copies without a file; save location can be set to Clipboard. <https://support.apple.com/en-am/102646>
- **GNOME:** saves to `~/Pictures/Screenshots` and copies to clipboard every time. **KDE Spectacle:** copy-or-save after capture, optional auto-copy.

This is a genuine design alternative and is analyzed in the [RFC](../proposals/temporary-screenshot-storage.md#alternatives-considered); it complements rather than replaces timed storage.

## Related AOSP development

Android Canary builds reportedly auto-delete the original standard screenshot after a scrolling ("Capture More") version is saved/shared, heading to Android 16 QPR3. That is narrow-flow cleanup, not user-chosen expiry, but it shows platform willingness to auto-delete screenshots in defined flows. <https://www.androidauthority.com/android-scrolling-screenshots-delete-original-3625827/>

## Comparison

| | Capture-time lifetime | Automatic cleanup | Permissions needed | Survives OEM killing | Trash recovery |
| --- | --- | --- | --- | --- | --- |
| Mark | Yes (overlay) | Yes | Overlay, storage, notifications, battery exemption | No (documented failure) | Own bin |
| Pinshot | Default 24h, pin to keep | Yes (WorkManager, inexact) | Media access | Mostly | System trash |
| Shots | Yes (overlay) | Yes | Storage, overlay, notifications | Undocumented | No (permanent) |
| SnapFade | Yes | Yes | All-files access, overlay | Sideload only | No |
| Samsung/Xiaomi | Share-triggered only | On share | None (native) | Yes | Unverified |
| **This proposal** | **Yes (preview chip + default)** | **Yes (idle maintenance)** | **None (native)** | **Yes** | **System trash** |
