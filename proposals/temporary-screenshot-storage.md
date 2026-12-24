# RFC: Temporary and Permanent Screenshot Storage Modes for Android

- **Author:** [AnonAmit](https://github.com/AnonAmit)
- **Status:** Draft proposal. Not implemented in Android, not submitted to AOSP, not endorsed by Google.
- **Date:** December 2026
- **Components affected:** SystemUI (`frameworks/base/packages/SystemUI`), MediaProvider (`packages/providers/MediaProvider`), Settings

## Abstract

Android screenshots are always permanent files. This proposal adds a second, opt-in storage mode: **temporary screenshots** that carry an expiration time chosen at capture (1 hour, 24 hours, 7 days, or 30 days), live in a dedicated collection, and are moved to trash automatically when they expire. Permanent screenshots keep today's behavior exactly, and permanent remains the default, so nothing changes for users who never touch the setting. The design reuses existing platform machinery — MediaStore's `DATE_EXPIRES` column, the `IS_TRASHED` state, and MediaProvider idle maintenance — rather than adding a new service, database, or background process. The concept itself is not new: third-party apps already implement timed screenshot deletion, but only by holding overlay, storage, and battery-exemption permissions and fighting OEM background limits. The argument of this RFC is that screenshot lifetime is a platform concern and should be supported natively.

## Motivation

A large share of screenshots are ephemeral by intent:

- OTPs, verification codes, and login screens
- Payment confirmations and receipts needed until a transaction settles
- Addresses, directions, Wi-Fi passwords, and other quick references
- Instructions or content captured to send to someone once
- Anything the user needs for hours or days, not years

Today each of these becomes a permanent file in `Pictures/Screenshots`. The costs are concrete:

1. **Clutter.** The Screenshots album grows without bound; finding a screenshot that matters gets harder.
2. **Manual cleanup burden.** Deleting requires opening a gallery, selecting items, and confirming — friction users postpone indefinitely.
3. **Privacy exposure.** Sensitive screenshots (codes, balances, chats) remain on the device, visible to any app with photo access and to anyone holding the unlocked phone, long after their purpose ends. They may also be backed up to cloud photo services as part of the Screenshots folder.
4. **Storage.** Individually small, collectively non-trivial, especially on low-storage devices.

Users already vote for this feature with installs: multiple Play Store apps exist solely to auto-delete screenshots after a timer, and OEMs ship partial versions ("delete after sharing" on Samsung One UI and Xiaomi MIUI/HyperOS). Desktop operating systems address the same need with clipboard-only capture. Android has no native equivalent of either. See [existing implementations](../research/existing-implementations.md) for the full comparison and [problem statement](../docs/problem-statement.md).

## Goals

1. Let the user decide a screenshot's lifetime at capture time, with at most one extra tap, and zero extra taps when using their configured default.
2. Automatic, reliable expiration that survives reboot, requires no foreground service or polling, and does not depend on any app staying alive.
3. No change whatsoever to permanent screenshot behavior, and permanent as the factory default.
4. Clear visibility: the user can always tell which screenshots are temporary and when they expire.
5. Easy conversion in both directions: temporary → permanent ("keep this") and permanent → temporary.
6. Protection against accidental loss: expiry moves items to trash first, so a mistaken timer is recoverable during the trash grace period.
7. Reuse existing MediaStore/MediaProvider machinery; no new system service, no new public API if avoidable.

## Non-goals

- **Secure erasure.** Ordinary deletion does not guarantee physical sanitization of flash storage, and this proposal does not claim otherwise. Users who need guaranteed destruction of sensitive content need a different mechanism.
- **Clipboard-only capture.** A real alternative (see [alternatives](../docs/alternatives.md)), but a different feature; it can complement, not replace, timed storage because many temporary screenshots still need to be shared, edited, or found again within their lifetime.
- **General media expiration.** This RFC scopes expiration to screenshots. Extending it to all media is a larger API decision.
- **Cloud deletion.** The platform cannot delete copies already synced to third-party cloud services. The design minimizes sync exposure (dedicated folder) and documents the limitation honestly.
- **Changing screenshot capture itself** (triggers, scroll capture, editing, sharing).

## Proposed behavior

### Modes

| | Permanent (default) | Temporary |
| --- | --- | --- |
| Location | `Pictures/Screenshots` (unchanged) | `Pictures/Temporary Screenshots` |
| Lifetime | Until manually deleted | Until chosen expiry, then moved to trash |
| Gallery visibility | Normal | Normal, in its own album, with expiry shown |
| Backup/sync | As today | Separate folder, so folder-level backup can exclude it |
| Conversion | Can be made temporary | Can be made permanent (clears expiry, moves folder) |

### Capture experience

The screenshot preview (shelf) already appears after capture with actions such as Edit and Share. This proposal adds **one** action chip reflecting the mode the screenshot was just saved in:

- If the default is permanent, the chip reads **"Temporary"** (clock icon). Tapping it opens a small duration picker (1 hour / 24 hours / 7 days / 30 days); choosing one converts this screenshot. Ignoring the preview changes nothing.
- If the default is temporary, the chip reads **"Temporary · 24h"** (showing the configured duration). Tapping it offers **"Keep permanently"** and duration changes.

Key properties: no modal prompt at capture, no decision forced on the user, zero extra taps for the common case, one tap to deviate. The alternative "always ask Temporary or Permanent after every screenshot" was rejected: it taxes every capture, including the majority the user does not care about, and trains users to dismiss without reading. See [user experience](../docs/user-experience.md).

### Settings

A new per-user setting, proposed under Settings → System → Screenshots (exact placement is an open question; AOSP currently has no screenshot settings screen):

- **Screenshot storage:** Permanent (default) / Temporary
- **Temporary duration:** 1 hour / 24 hours / 7 days / 30 days (default 24 hours), shown when Temporary is selected
- A count of current temporary screenshots and a shortcut to view/manage them

### Expiration

- Expiry time is stored as an absolute epoch timestamp (`DATE_EXPIRES`) in MediaProvider's database, so it persists across reboot with no re-registration.
- When expiry passes, MediaProvider idle maintenance — the same mechanism that already purges expired pending and trashed items — moves the item to trash (`IS_TRASHED = 1`) with a trash expiry, after which existing purge deletes the file.
- Timing is **approximate by design**: deletion happens at or after expiry, typically at the next idle period, matching how trashed-item purge already behaves. The UI must say "deleted after 24 hours," not promise an exact second. This is also why sub-hour durations are not offered: idle-maintenance granularity would make a 5-minute promise misleading.
- No notification on expiry by default. The preview chip, the dedicated album, and gallery expiry badges provide visibility without nagging. (An optional reminder is an open question, not part of the core proposal.)

### Conversion and manual management

- **Keep permanently:** clears expiry and moves the file to `Pictures/Screenshots`.
- **Make temporary / change duration:** sets or updates expiry and moves the file to the temporary collection.
- **Delete now:** existing gallery/trash flows apply unchanged.
- **Bulk management:** because temporary screenshots are one MediaStore collection (folder/bucket), any gallery can already select-all within that album; no new bulk UI is required for v1.

## Technical architecture

Summary; full detail in [technical design](../docs/technical-design.md) and [architecture](../docs/architecture.md).

**Today** (verified in AOSP source, see [code analysis](../research/aosp-code-analysis.md)): `TakeScreenshotExecutor` → per-display `ScreenshotController` → `ImageCapture` (bitmap) → `ImageExporter`, which inserts a `MediaStore.Images` row with `RELATIVE_PATH = Pictures/Screenshots`, `IS_PENDING = 1`, `DATE_EXPIRES = now + 24h` (pending-entry TTL), writes the image, then publishes with `IS_PENDING = 0`, `DATE_EXPIRES = null`. Preview actions are supplied through `ScreenshotActionsProvider` / `ScreenshotShelfViewProxy`.

**Proposed changes:**

1. **SystemUI:** read the default mode/duration setting; pass mode to `ImageExporter`; add the mode chip action to the actions provider; chip tap updates the saved item (move + set/clear expiry) as the item's owner.
2. **ImageExporter:** for temporary mode, insert with `RELATIVE_PATH = Pictures/Temporary Screenshots` and, on publish, keep a `DATE_EXPIRES` of capture time + chosen duration instead of clearing it, together with a temporary flag (see below).
3. **MediaProvider:** the one substantive platform change. Today `DATE_EXPIRES` is read-only for apps and only meaningful for pending/trashed items, with the provider computing it. This proposal extends it: a published item flagged temporary may carry an owner-set `DATE_EXPIRES`, and idle maintenance transitions expired temporary items to trash instead of deleting them outright. Whether the flag is a new hidden column, or derivable from `DATE_EXPIRES != null AND IS_PENDING = 0 AND IS_TRASHED = 0`, is the central open design decision — the derivable form needs no schema change but makes the state machine implicit; an explicit internal column is clearer and safer against future uses of `DATE_EXPIRES`. This RFC recommends the explicit internal (non-public-API) column, with the public read semantics of `DATE_EXPIRES` unchanged so gallery apps can display expiry without any new API.
4. **Settings:** new per-user keys (proposed `Settings.Secure`, matching screenshot ownership and the existing scroll-capture setting precedent) plus the settings UI. No public `Settings` constant is required initially, keeping this out of public API surface; see [open questions](../docs/open-questions.md) on API review implications.

No new service, no `JobScheduler` job, no alarm, no foreground service: cleanup rides existing idle maintenance, which already runs for pending/trashed expiry and already handles reboot (state is in the provider database) and long-offline safeguards.

## Implementation strategy

Phased, each phase independently useful:

1. **Phase 0 — validation prototype (no platform change):** a SystemUI-fork or app-level prototype tracking temporary URIs in a private database with `JobScheduler` cleanup, purely to validate UX (chip wording, durations, conversion). This is explicitly *not* the proposed shipping architecture; it exists to de-risk the interaction design.
2. **Phase 1 — platform core:** MediaProvider temporary flag + `DATE_EXPIRES` extension + idle-maintenance transition to trash; SystemUI mode plumbing and preview chip; Settings UI. Behind a feature flag, default off/permanent.
3. **Phase 2 — polish:** gallery expiry badges (using public `DATE_EXPIRES`), Settings count/manage entry, accessibility pass, CTS/platform tests.

A realistic note: an AOSP build requires roughly 400 GB disk and 64 GB RAM per official documentation, and external feature patches to `frameworks/base` are accepted at Google code owners' discretion. The recommended first step is therefore the Issue Tracker feature request, not a patch. See [open questions](../docs/open-questions.md).

## Alternatives considered

Full analysis in [alternatives](../docs/alternatives.md). In brief:

- **Clipboard-only capture** (Windows/macOS model): excellent for share-and-forget, but the screenshot is undiscoverable afterward, uneditable in gallery flows, and lost on clipboard overwrite. Complementary, not a substitute.
- **App-level auto-deleters** (status quo): proven demand, but require overlay/storage/battery permissions, die under OEM background killing, and cannot guarantee cleanup. This is the problem, not the solution.
- **SystemUI-private registry** (track URIs + expiry in SystemUI's own database): no MediaProvider change, but gallery apps cannot see expiry, state is lost if SystemUI data is cleared, and items moved/renamed by other apps orphan. Acceptable for a prototype, wrong for the platform.
- **Hard delete at expiry** instead of trash: better for sensitive content, worse for accidental loss. The RFC chooses trash-first with a shortened, clearly documented grace; the trade-off and a possible "delete immediately at expiry" setting are discussed in [security and privacy](../docs/security-and-privacy.md).
- **Ask on every capture:** rejected on friction grounds (above).
- **Auto-archive instead of delete** (Google Photos' existing 30-day screenshot archive): hides clutter but keeps sensitive files and storage cost; does not meet the goal.

## Security implications

- Expiration and conversion operations must be restricted to the item's owner and privileged system components, under existing MediaStore ownership rules; a third-party app must not be able to make another app's media temporary or extend/shorten its life. The MediaProvider change must enforce this in the provider, not rely on caller honesty.
- Temporary state must never silently become permanent: editing a temporary screenshot in an editor app creates a new, permanent copy owned by the editor — this must be documented in UX copy where feasible, since users may assume the edit inherits expiry.
- No new permissions are introduced for apps. Reading `DATE_EXPIRES` is already possible for apps with media access; exposing *when* a screenshot will be deleted is low-sensitivity metadata, but the temporary flag itself should remain internal unless API review decides otherwise.

## Privacy implications

- The feature reduces retention of sensitive screenshots, but with honest limits: expiry is approximate (idle maintenance), trash grace extends retention, cloud copies already synced are unaffected, and deletion is not secure erasure. UI copy must not overpromise ("will be deleted after…" not "will be gone at…", never "securely erased").
- The dedicated `Pictures/Temporary Screenshots` folder lets folder-based backup (e.g. Google Photos device-folder backup) exclude temporary screenshots; whether backup defaults exclude it is outside AOSP's control and is flagged as an open question for Google Photos/OEM galleries.
- Expiry metadata itself can reveal behavior patterns (that a screenshot was temporary); this is comparable to existing `DATE_ADDED` exposure and acceptable, but noted.

## Performance implications

Negligible by construction: no polling, no wakeups, no foreground service. Cleanup is a bounded, indexed query (`DATE_EXPIRES` in the past, temporary flag set) folded into idle maintenance that already runs. Capture path adds one settings read and, on chip tap, one MediaStore update + file move. See [performance](../docs/performance.md).

## Compatibility considerations

- Permanent mode is byte-for-byte today's behavior; devices and users who never enable temporary mode are unaffected.
- Temporary screenshots are ordinary `MediaStore.Images` rows in a normal folder: existing galleries, photo pickers, and share targets work without changes. Expiry badges are progressive enhancement via the existing public `DATE_EXPIRES` column.
- OEM screenshot folders vary today (e.g. `DCIM/Screenshots` on some devices); the temporary collection name/path should be defined relative to the OEM's screenshot location or standardized as `Pictures/Temporary Screenshots` — an open question.
- Multi-user: setting and collection are per user, following MediaStore user isolation. Work-profile screenshot policy is unchanged.
- Rollback: if the feature is disabled after use, existing temporary items should convert to permanent (clear expiry) rather than being deleted by a disabled feature.

## Testing strategy

- **MediaProvider unit tests:** temporary flag + `DATE_EXPIRES` set/clear by owner vs non-owner (must fail), idle-maintenance transition temporary → trash → purge, clock-jump and long-offline safeguards, reboot persistence.
- **SystemUI tests:** mode chip state for both defaults, duration picker, conversion updates, preview dismissal leaves mode unchanged.
- **Integration:** capture in each mode; verify folder, `DATE_EXPIRES`, gallery visibility; advance clock / run idle maintenance (`MediaStore.runIdleMaintenance`) and verify trash transition; convert before expiry and verify survival.
- **Edge cases:** timezone change (no effect — epoch based), manual clock forward/backward, device off past expiry, storage full during move, item deleted by user before expiry, item edited/shared, user switch, feature disabled with pending temporary items.
- CTS only if public API semantics change; otherwise platform tests. See [technical design](../docs/technical-design.md) for the edge-case matrix.

## Unresolved questions

Tracked in [open questions](../docs/open-questions.md). The most important:

1. Explicit internal temporary column vs deriving state from `DATE_EXPIRES`?
2. Trash grace duration for expired temporary items: standard ~30 days, shortened, or user-configurable? Hard-delete option?
3. Should cloud backup exclude the temporary folder by default, and who owns that decision (AOSP cannot decide for Google Photos)?
4. Settings placement and naming; duration set (is 1 hour the right minimum given idle-maintenance granularity)?
5. Is a public API (e.g. letting apps create temporary media) desirable later, with API Council review, or should this stay screenshot-only and internal?

## References

- AOSP SystemUI screenshot source: <https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/packages/SystemUI/src/com/android/systemui/screenshot/ImageExporter.java>
- MediaStore columns (`DATE_EXPIRES`, `IS_PENDING`, `IS_TRASHED`): <https://developer.android.com/reference/android/provider/MediaStore.MediaColumns>
- MediaProvider overview: <https://source.android.com/docs/core/media/media-provider>
- Scoped storage: <https://source.android.com/docs/core/storage/scoped>
- Reporting bugs / feature requests: <https://source.android.com/docs/setup/contribute/report-bugs>
- Submitting patches: <https://source.android.com/docs/setup/contribute/submit-patches>
- Supporting research: [aosp-code-analysis.md](../research/aosp-code-analysis.md), [existing-implementations.md](../research/existing-implementations.md), [issue-tracker-research.md](../research/issue-tracker-research.md)
