# AOSP Code Analysis: How Screenshots Work Today

Research conducted December 2026 against AOSP source on android.googlesource.com and official documentation. Where a file was verified on the `main` branch, that is stated; where only a commit-pinned version could be opened, the commit is cited and current-`main` identity is marked unverified rather than assumed. Since 2025, public AOSP development branches lag Google's internal branch, so any implementation work must re-verify against `android-latest-release`.

## Where screenshots live

SystemUI is at `frameworks/base/packages/SystemUI` in the `platform/frameworks/base` repository (not `platform/packages/SystemUI`). Screenshot code is in:

```text
packages/SystemUI/src/com/android/systemui/screenshot/
```

## Capture flow

| Component | Role | Source |
| --- | --- | --- |
| `TakeScreenshotExecutor.kt` | Receives the request from `TakeScreenshotService`, creates per-display controllers | [source](https://android.googlesource.com/platform/frameworks/base/+/04d5af78c3d1/packages/SystemUI/src/com/android/systemui/screenshot/TakeScreenshotExecutor.kt) (commit-pinned) |
| `ScreenshotController.java` | "Controls the state and flow for screenshots"; coordinates capture, saving, preview actions, scroll capture | [source](https://android.googlesource.com/platform/frameworks/base/+/0322e156a743/packages/SystemUI/src/com/android/systemui/screenshot/ScreenshotController.java) (commit-pinned) |
| `ImageCapture.kt` / `ImageCaptureImpl.kt` | Captures the display/task bitmap via `IWindowManager.captureDisplay`; does not save | [source](https://android.googlesource.com/platform/frameworks/base/+/8a6b5edaf6ac47582e153a787db45e5d9f2ddd34/packages/SystemUI/src/com/android/systemui/screenshot/ImageCaptureImpl.kt) (commit-pinned) |
| `ImageExporter.java` | Saves the bitmap to MediaStore (verified on `main`, below) | [source](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/packages/SystemUI/src/com/android/systemui/screenshot/ImageExporter.java) |
| `ScreenshotShelfViewProxy.kt` | Controls the screenshot preview ("shelf") view and view model; dismissal, accessibility, focus | [source](https://android.googlesource.com/platform/frameworks/base/+/81a9ac4ded23/packages/SystemUI/src/com/android/systemui/screenshot/ScreenshotShelfViewProxy.kt) (commit-pinned) |
| `ScreenshotActionsProvider.kt` | Supplies preview actions (preview tap → edit, Edit, Share); actions can be deferred until saving completes | [source](https://android.googlesource.com/platform/frameworks/base/+/c5aac9cc462a/packages/SystemUI/src/com/android/systemui/screenshot/ScreenshotActionsProvider.kt) (commit-pinned) |
| `ActionIntentCreator.kt` | Builds share/edit intents | [source](https://android.googlesource.com/platform/frameworks/base/+/cf605f0e8bed/packages/SystemUI/src/com/android/systemui/screenshot/ActionIntentCreator.kt) (commit-pinned) |

Notes and caveats:

- A `screenshotShelfUi2()` feature flag gates newer shelf behavior in the controller version examined; whether it is enabled by default on current release builds was **not verified**.
- No delete action was present in the actions-provider version examined. (LineageOS adds a delete chip downstream; see [existing implementations](existing-implementations.md).) Current-`main` action wiring should be re-verified before implementation.
- A later `ScreenshotActionsController.kt` layer between provider and view model was observed in a diff; full current architecture should be re-verified.
- Notification behavior: in the controller/executor versions examined, the notification controller is used for capture **errors**; older versions posted saving/saved notifications with actions. Current notification method set was **not verified** and older behavior must not be presented as current.

## Saving: ImageExporter (verified on main)

`ImageExporter.java` on `main` ([source](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/packages/SystemUI/src/com/android/systemui/screenshot/ImageExporter.java)):

- Inserts into `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` (user ID applied), via `ContentResolver.insert`.
- `RELATIVE_PATH = Environment.DIRECTORY_PICTURES + "/" + Environment.DIRECTORY_SCREENSHOTS` → `Pictures/Screenshots`.
- Insert metadata includes `DISPLAY_NAME` (`Screenshot_yyyyMMdd-HHmmss.png` pattern; display-suffixed variant for non-default displays), `MIME_TYPE` (PNG by default; JPEG/WebP supported), `DATE_ADDED`/`DATE_MODIFIED`, **`IS_PENDING = 1`**, and **`DATE_EXPIRES = capture time + 24 hours`** (`PENDING_ENTRY_TTL`).
- Writes the bitmap, writes EXIF (image unique ID, software tag, dimensions, timestamp with timezone offset), then **publishes**: `IS_PENDING = 0`, **`DATE_EXPIRES = null`**.
- On export failure after URI creation, deletes the URI.

Key conclusion: the only expiration in today's screenshot flow is the 24-hour pending-entry TTL, cleared on publish. **A published screenshot never expires.** The proposed feature is, mechanically, "on publish, keep a user-chosen `DATE_EXPIRES` and mark the item temporary" plus MediaProvider support for that state.

## MediaStore / MediaProvider machinery

Verified from official documentation:

- **`DATE_EXPIRES`** (API 29, epoch seconds): "typically only meaningful in the context of `IS_PENDING` or `IS_TRASHED`"; read-only for apps, computed by the provider; pending typically 7 days, trashed typically 30 days; expired items are deleted automatically, typically at the next idle period. <https://developer.android.com/reference/android/provider/MediaStore.MediaColumns>
- **`IS_PENDING`** (API 29): while set, only the owner can open the file. Same reference.
- **`IS_TRASHED`** (API 30): trashed items retained until `DATE_EXPIRES`. Android 11 also added bulk consent requests `createTrashRequest` / `createDeleteRequest` / `createWriteRequest` (single user dialog). <https://source.android.com/docs/core/media/media-provider>
- **Idle maintenance** performs expiry deletion; AOSP tests exercise it via `MediaStore.runIdleMaintenance`, including a safeguard that extends items expired long ago (more than roughly a week) instead of deleting immediately — protection against long-offline/clock-jump mass deletion. <https://android.googlesource.com/platform/packages/providers/MediaProvider/+/4e1de7fb0aac4f4437982ed2d54690f7a306f7ac/tests/src/com/android/providers/media/IdleServiceTest.java>
- **Ownership:** apps freely modify/delete their own media; other apps' media needs user consent, with exceptions for system gallery and all-files access. `MANAGE_MEDIA` (API 31) allows modify/delete without confirmation for eligible apps. <https://source.android.com/docs/core/storage/scoped>, <https://developer.android.com/reference/android/Manifest.permission>
- **No per-item backup-exclusion flag** exists in documented `MediaColumns`; exclusion today is folder-level (e.g. Google Photos device-folder backup). <https://support.google.com/photos/answer/9343965>
- **No dedicated screenshot collection** in MediaStore; screenshots are ordinary `Images` rows distinguished by path/bucket.

## Settings

- `core/java/android/provider/Settings.java` on `main` contains no screenshot-specific key (full-file search). <https://android.googlesource.com/platform/frameworks/base/+/main/core/java/android/provider/Settings.java>
- Precedent: scroll capture reads a per-user value from `Settings.Secure` by string key (`ScrollCaptureController.SETTING_KEY_MAX_PAGES`). A default screenshot mode fits the same pattern.
- Screenshot sound is handled by `ScreenshotSoundController` with no Settings toggle in the version examined.

## Scheduling and clocks (for cleanup design)

- `JobScheduler` persisted jobs survive reboot; `WorkManager` is an app-level Jetpack library (15-minute minimum periodic interval, inexact under Doze) — appropriate for apps, not the platform mechanism. <https://developer.android.com/develop/background-work/background-tasks/persistent>
- `AlarmManager` alarms are cleared on reboot and need re-registration.
- `System.currentTimeMillis()` (wall clock) can jump; `elapsedRealtime()` is monotonic but resets at reboot, so it cannot store a multi-day deadline. Epoch `DATE_EXPIRES` + trash grace + idle-maintenance safeguards is the robust combination. <https://developer.android.com/reference/android/os/SystemClock>

## Implications for the proposal

1. The capture/preview side needs only small, well-localized changes: mode-aware `ImageExporter` publish, one preview chip action, one settings read.
2. The substantive change is in MediaProvider: allowing `DATE_EXPIRES` on a published, temporary-flagged item and transitioning expired temporary items to trash in idle maintenance.
3. No new service or scheduler is needed; expiry state persists in the provider database across reboot.
4. Exact current-`main`/`android-latest-release` state of the shelf/actions/notification files must be re-verified before any patch; several files above were verified at pinned commits only.
