# AOSP Code Analysis: How Screenshots Work Today

Research conducted December 2026 against AOSP source on android.googlesource.com and official documentation. Since 2025, public AOSP branches lag Google's internal branch; main-vs-release differences are **unknown / not yet checked**, and everything below must be re-verified on `android-latest-release` before any patch.

## Source-verification record

| Repository | Ref | Commit | Files / methods | Corroboration |
| --- | --- | --- | --- | --- |
| platform/frameworks/base | main | not recorded | `ImageExporter.java`; `core/java/android/provider/Settings.java` | — |
| platform/frameworks/base | pinned | `04d5af78c3d1` | `TakeScreenshotExecutor.kt` | — |
| platform/frameworks/base | pinned | `0322e156a743` | `ScreenshotController.java` | — |
| platform/frameworks/base | pinned | `8a6b5edaf6ac47582e153a787db45e5d9f2ddd34` | `ImageCaptureImpl.kt` | — |
| platform/frameworks/base | pinned | `81a9ac4ded23` | `ScreenshotShelfViewProxy.kt` | — |
| platform/frameworks/base | pinned | `c5aac9cc462a` | `ScreenshotActionsProvider.kt` | — |
| platform/frameworks/base | pinned | `cf605f0e8bed` | `ActionIntentCreator.kt` | — |
| platform/packages/providers/MediaProvider | main | not recorded | `IdleService.java` (`onIdleMaintenance` entry) | `IdleServiceTest` (below) |
| platform/packages/providers/MediaProvider | pinned | `4e1de7fb0aac4f4437982ed2d54690f7a306f7ac` | `tests/.../IdleServiceTest.java` (`testExtendTrashedItemExpiresOverOneWeek`, `testDeleteExpiredTrashedItem`) | — |
| MediaProvider (mirror) | pinned mirror | not recorded | `MediaProvider.onIdleMaintenance` → `deleteOrExtendExpiredItems`, `extendExpiredItem`; `FileUtils.computeDateExpires` / `computeDataFromValues` / `computeValuesFromData` | Entry point + behaviour corroborated by `IdleService` (main) and `IdleServiceTest` (pinned); body itself not read on main |

Pinned files are not confirmed identical to current `main`; short SHAs are as cited in the source links below.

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

Key conclusion: the only expiration in today's screenshot flow is the 24-hour pending-entry TTL, cleared on publish. **A published screenshot never expires**, and current AOSP does not support published-item expiry: `computeDateExpires` strips caller expiry (below), so SystemUI cannot simply keep `DATE_EXPIRES` on publish — a MediaProvider change is required.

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

- `WorkManager` is app-level (15-minute minimum, inexact under Doze) and `AlarmManager` alarms clear on reboot; neither fits a platform lifecycle. Wall-clock epoch expiry can jump with clock changes; `elapsedRealtime()` resets at reboot and cannot store a multi-day deadline — hence epoch `DATE_EXPIRES` + trash grace + maintenance safeguards. <https://developer.android.com/reference/android/os/SystemClock>

## MediaProvider maintenance: what exists vs what must be added

Verified December 2026. `IdleService` on `main` is a `JobService` scheduled periodically (24 h, requires charging + device idle) that calls `MediaProvider.onIdleMaintenance(signal)`; stopping cancels the signal. <https://android.googlesource.com/platform/packages/providers/MediaProvider/+/refs/heads/main/src/com/android/providers/media/IdleService.java> The maintenance body (`MediaProvider.onIdleMaintenance` → `deleteOrExtendExpiredItems`, read at a pinned mirror commit and corroborated by `IdleServiceTest` at the commit cited above; re-verify on `android-latest-release` before patching) behaves as follows:

- **Selection has no state filter.** `deleteOrExtendExpiredItems` queries `files` for `DATE_EXPIRES < now AND volume_name IN (external volumes)` inside `runWithTransaction`. It does **not** check `IS_PENDING` or `IS_TRASHED`. Any published row carrying a past `DATE_EXPIRES` would be treated as expired today.
- **Expired within the last week → deleted** via the provider's own `delete(Files.getContentUri(volume, id), …)`. **Expired more than a week ago → extended**: `extendExpiredItem` renames the file to embed the new expiry (`.trashed-<epoch>-<name>` / `.pending-…` pattern) and updates `DATA` + `DATE_EXPIRES` (`updateDatabaseForExpiredItem`, `renameInLowerFsAndInvalidateFuseDentry`), extending by `DEFAULT_DURATION_EXTENDED` (7 days). This is the long-offline/clock-jump safeguard; `IdleServiceTest.testExtendTrashedItemExpiresOverOneWeek` and `testDeleteExpiredTrashedItem` cover both branches.
- **Expiry is filename-encoded for pending/trashed items.** `FileUtils.computeDataFromValues` builds `.pending-<epoch>-<name>` / `.trashed-<epoch>-<name>`; `computeValuesFromData` parses that pattern back into `IS_PENDING`/`IS_TRASHED`/`DATE_EXPIRES`, and for any non-matching filename sets both flags 0 and `DATE_EXPIRES = null`. A rescan of a published temporary file with a normal name would therefore clear its expiry unless this logic learns the temporary state.
- **Apps cannot set `DATE_EXPIRES`.** `FileUtils.computeDateExpires` strips any caller-supplied value and derives it only from `IS_PENDING`/`IS_TRASHED` toggles (pending → now + 7 days, trashed → now + 30 days, clearing either → null). SystemUI publishing with `IS_PENDING = 0` gets `DATE_EXPIRES = null` by construction; keeping a user-chosen expiry requires changing this derivation, not just `ImageExporter`.
- **Trashing is a rename + row update, not a flag flip alone.** Setting `IS_TRASHED` (the only column `createTrashRequest` may mutate) flows through the update path into the `.trashed-<epoch>-` filename and a fresh 30-day `DATE_EXPIRES`. The extension path shows the ordering risk explicitly: database update first, then `Os.rename`; a rename failure after a successful row update leaves row and file disagreeing until a later pass, and same-name collisions raise `SQLiteConstraintException` with a retry at an adjusted timestamp.
- **Unmounted volumes are skipped** by the volume filter; their expired items wait until the volume returns or is forgotten as stale.

| Behaviour | Exists today | Proposed extension | Evidence status |
| --- | --- | --- | --- |
| Periodic idle cleanup | `IdleService` job → `onIdleMaintenance` | Reuse unchanged | Verified on `main` |
| Expired pending/trashed purge | `deleteOrExtendExpiredItems` deletes (≤1 week) or extends (>1 week) | Unchanged for those states | Verified (pinned) + tests |
| Published item with `DATE_EXPIRES` | Would be **deleted**, not trashed — no state filter | Must branch: temporary → trash, never straight to delete | Verified selection; branch unbuilt |
| Setting expiry on publish | `computeDateExpires` forces null when unpending | Provider-side derivation for temporary flag + bounded duration | Verified blocker; fix unbuilt |
| Scan/rescan stability | Non-prefixed filename ⇒ expiry cleared | Temporary state must survive scan (flag, not filename) | Verified risk; fix unbuilt |
| Trash transition | Rename to `.trashed-<epoch>-`, 30-day expiry | Reuse for expired temporary items | Verified mechanism; reuse untested |
| Long-offline safeguard | >1 week expired ⇒ extend 7 days | Decide semantics for temporary items (extend, trash with grace, or both) | Existing behaviour verified; policy open |

Open validation questions, and what would answer each:

1. **Identification:** can maintenance select *only* intended temporary items (flag + owner + state), never a stray published row with `DATE_EXPIRES`? — Code inspection of the new selection + unit test with decoy rows.
2. **Move/edit by another app:** does expiry follow the row (`_ID`) after rename/move, and does rescan preserve it? — Device test with a gallery move + `runIdleMaintenance`.
3. **Atomicity:** if rename fails after the row update (or the process dies between), does the next pass reconcile row vs file without data loss or double-trash? — Fault-injection unit test; the extension path's ordering is the precedent to study.
4. **Storage unavailable:** unmounted volume, full storage during conversion/rename — item must stay temporary and retry, never vanish. — Device test with volume unmount.
5. **Safeguard semantics:** a temporary item expiring while the device is off for a month hits the >1-week extension branch — is extending a *published* item's filename/expiry acceptable, or must it go to trash with grace instead? — Design decision + test; current code would rename it, which must not happen silently.
6. **Concurrency:** user converts/deletes, or a delete request lands, while maintenance processes the same row. — Transaction/locking inspection + concurrent-update test; `runWithTransaction` covers the query loop, but the per-item `delete()` call re-enters the provider.

Until these are answered with code and tests, the lifecycle is **promising but unproven**; nothing in this repository should be read as claiming it already works.

## Implications for the proposal

1. The capture/preview side needs small, well-localized changes: mode-aware `ImageExporter` publish, one preview chip action, one settings read — plus a Settings surface for the default mode.
2. The substantive, unproven change is in MediaProvider: a new published-temporary state (`computeDateExpires`/`computeValuesFromData` must preserve it), and a new maintenance branch (expired temporary → trash) that must run *instead of* today's delete-or-extend handling for those rows.
3. No new service or scheduler is needed *if* that branch validates; expiry state would persist in the provider database across reboot.
4. Exact current-`main`/`android-latest-release` state of the shelf/actions/notification and MediaProvider files must be re-verified before any patch; several files above were verified at pinned commits only.
