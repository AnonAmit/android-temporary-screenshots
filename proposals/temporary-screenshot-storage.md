# RFC: Temporary and Permanent Screenshot Storage Modes for Android

- **Author:** [AnonAmit](https://github.com/AnonAmit)
- **Status:** Draft proposal, filed as [Issue Tracker 600392166](https://issuetracker.google.com/issues/600392166) (Framework, status New at filing). Not implemented in Android and not endorsed by Google; filed is not accepted.
- **Date:** December 2026
- **Components affected:** SystemUI (`frameworks/base/packages/SystemUI`), MediaProvider (`packages/providers/MediaProvider`), Settings

## Abstract

Android screenshots are always permanent files. This proposal adds an opt-in **temporary** mode: a duration chosen at capture (1 hour, 24 hours, 7 days, or 30 days), a dedicated collection, and automatic move to trash once eligible for cleanup. Permanent keeps today's behavior and remains the default. The design aims to reuse MediaStore's `DATE_EXPIRES`, `IS_TRASHED`, and MediaProvider idle maintenance instead of a new service or database — **promising but unproven**, because today's maintenance only deletes or extends expired pending/trashed items; a published temporary item needs a new provider state and transition that do not exist yet (see [Lifecycle validation](#lifecycle-validation)). Scope: SystemUI, MediaProvider, Settings; gallery support optional. Temporary does not mean "disappears everywhere": backed-up/synced copies are unaffected. The concept is not new — third-party apps do timed deletion with overlay/storage/battery permissions — but screenshot lifetime is a platform concern and should be native.

## Motivation

People capture screenshots for reasons with wildly different time horizons. An OTP matters for a minute, a boarding pass for a day, a payment confirmation until the money lands, a whiteboard photo for a semester. The user knows the intended lifetime at capture time — that is exactly when the information is available — but Android gives them no way to express it. Every screenshot becomes a permanent file in `Pictures/Screenshots`. The costs:

1. **Clutter.** The Screenshots album grows without bound; finding a screenshot that matters gets harder.
2. **Manual cleanup burden.** Deleting requires opening a gallery, selecting items, and confirming — friction users postpone indefinitely.
3. **Privacy exposure.** Sensitive screenshots (codes, balances, chats) remain on the device, visible to any app with photo access and to anyone holding the unlocked phone, long after their purpose ends. They may also be backed up to cloud photo services as part of the Screenshots folder. This is daily behavior in markets where screenshot-sharing of payment confirmations is routine.
4. **Storage.** Individually small, collectively non-trivial, especially on low-storage devices.

Existing workarounds do not close the gap:

| Workaround | Why it falls short |
| --- | --- |
| Manual deletion | Friction; postponed forever; bulk selection is error-prone |
| Third-party auto-deleter apps (Mark, Pinshot, Shots, SnapFade) | Overlay, storage, notification, or battery-exemption permissions; depend on background survival; break under OEM background killing; folder-path heuristics differ per OEM |
| Samsung/Xiaomi "delete after sharing" | Only covers share-from-toolbar; no timer; no keep-for-a-week case |
| Google Photos auto-archive (30 days) | Hides, does not delete; fixed period; Photos-only; file and cloud copy remain |
| Files by Google "old screenshots" cleanup | Manual confirmation; after-the-fact, not at capture |
| LineageOS delete chip | Manual, immediate; no lifetime concept |
| Clipboard-only capture (desktop model) | Not available natively on Android; loses discoverability, editing, and re-sharing |

Demand is demonstrated: maintained apps exist solely for timed screenshot deletion and OEMs ship partial versions. See [existing implementations](../research/existing-implementations.md).

## Goals

1. Let the user decide a screenshot's lifetime at capture time, with at most one extra tap, and zero extra taps when using their configured default.
2. Automatic, reliable expiration that survives reboot, requires no foreground service or polling, and does not depend on any app staying alive.
3. No change whatsoever to permanent screenshot behavior, and permanent as the factory default.
4. Clear visibility: the user can always tell which screenshots are temporary and when they expire.
5. Easy conversion in both directions: temporary → permanent ("keep this") and permanent → temporary.
6. Protection against accidental loss: expiry moves items to trash first, so a mistaken timer is recoverable during the trash grace period.
7. Reuse existing MediaStore/MediaProvider machinery; no new system service, no new public API if avoidable.

## Non-goals

- **Secure erasure.** Ordinary deletion does not guarantee physical sanitization of flash storage, and this proposal does not claim otherwise.
- **Clipboard-only capture.** A real alternative (see [Alternatives](#alternatives-considered)), but a different feature; it can complement, not replace, timed storage because many temporary screenshots still need to be shared, edited, or found again within their lifetime.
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
| Backup/sync | As today | Separate folder makes folder-level backup exclusion *possible, not guaranteed*; cloud copies already synced survive local expiry |
| Conversion | Can be made temporary | Can be made permanent (clears expiry, moves folder) |

### Capture experience

The screenshot preview (shelf) already appears after capture with actions such as Edit and Share. This proposal adds **one** action chip reflecting the mode the screenshot was just saved in:

```text
Default = Permanent:    [ thumbnail ]  [ Edit ]  [ Share ]  [ ◷ Temporary ]
Default = Temporary:    [ thumbnail ]  [ Edit ]  [ Share ]  [ ◷ Temporary · 24h ]
```

- If the default is permanent, tapping **Temporary** opens a compact duration sheet (1 hour / 24 hours / 7 days / 30 days); choosing one converts this screenshot and the chip updates. Ignoring the preview changes nothing.
- If the default is temporary, the screenshot is already temporary and the chip is informational; tapping it offers **Keep permanently** and duration changes. The chip must be visible, not hidden in a menu: the user should never be surprised that a screenshot will expire.

Key properties: no modal prompt, no forced decision, zero extra taps normally, one to deviate. "Always ask after every screenshot" was rejected: it taxes every capture and gets dismissed reflexively, producing the accidental outcomes the feature exists to prevent.

Accessibility and copy rules: the chip carries a clock icon **plus a text label** (never icon-only for a destructive-adjacent action); TalkBack announces "Screenshot saved, temporary, expires after 24 hours" or "Screenshot saved" for permanent; the duration sheet uses standard list/radio semantics; expiry badges must not rely on color alone; all actions are reachable one-handed and with switch access, with no swipe-only gestures. Copy must say "expires after 24 hours," never "deleted at" an exact time or a secure-erasure promise — expiry is eligibility, cleanup may run later (see [Expiration](#expiration)).

No notifications by default — neither at capture (the chip covers it) nor at expiry (a notification per expired screenshot would be spam, and the trash grace is the recovery path). An optional pre-expiry reminder is an [open question](#open-questions), not core scope.

Conceptual mockups: [assets/mockups](../assets/mockups/README.md). They are design concepts, not real Android UI.

### Settings

A new per-user setting, proposed under Settings → System → Screenshots (exact placement is an open question; AOSP currently has no screenshot settings screen):

```text
Screenshots
  Screenshot storage        Permanent / Temporary
  Delete temporary after    1 hour / 24 hours / 7 days / 30 days
                            (visible when Temporary is selected)
  Temporary screenshots     12 · expires next in 3 hours   >
```

The last row opens the temporary album in the gallery for bulk review, conversion, or deletion.

### Expiration

**Expiration is eligibility, not a deletion deadline.** The chosen duration sets when an item becomes eligible for cleanup; MediaProvider maintenance runs periodically while the device is idle/charging and may process it hours later (or after the device is next powered on). A "1 hour" screenshot is therefore *not* guaranteed gone within an hour, and no UI copy may imply otherwise.

- Expiry time is stored as an absolute epoch timestamp (`DATE_EXPIRES`) in MediaProvider's database, so it persists across reboot with no re-registration.
- Once eligible, idle maintenance would move the item to trash (`IS_TRASHED = 1`), after which normal trash retention and purge apply. This transition does not exist today: current maintenance (`deleteOrExtendExpiredItems`) selects every row with a past `DATE_EXPIRES` on a mounted volume — with no pending/trashed filter — and deletes it, or extends it if it expired more than a week ago. A published temporary item must therefore be branched to trash *instead of* that handling; see [Lifecycle validation](#lifecycle-validation).
- Sub-hour durations are not offered: idle-maintenance granularity would make a 5-minute promise misleading, and a 1-minute timer is a foot-gun.

### Conversion and manual management

- **Keep permanently:** clears expiry and moves the file to `Pictures/Screenshots`.
- **Make temporary / change duration:** sets or updates expiry and moves the file to the temporary collection.
- **Delete now:** existing gallery/trash flows apply unchanged.
- **Bulk management:** temporary screenshots are one MediaStore collection (folder/bucket), so any gallery can already select-all within that album; no new bulk UI is required for v1.
- Gallery apps can badge each item with time remaining ("Expires tomorrow") using the existing public `DATE_EXPIRES` column. This is progressive enhancement; without it, the album name still communicates intent.

Accidental-loss protection, in layers: permanent default; mode always visible on the chip when temporary; expiry goes to trash, not immediate deletion; clock-jump/long-offline safeguards in idle maintenance; durations start at 1 hour.

## Technical design

Design principles: reuse MediaStore/MediaProvider expiry machinery instead of a parallel tracker; no new service, job, alarm, or foreground process; temporary is strictly opt-in; state lives in MediaProvider's database so reboot and process death are non-events; every ambiguous failure resolves toward keeping the file, not deleting it.

### How screenshots work today (verified)

Verified against AOSP source and official documentation in December 2026; full detail and caveats in [AOSP code analysis](../research/aosp-code-analysis.md). `TakeScreenshotExecutor` → per-display `ScreenshotController` → `ImageCapture` (bitmap) → `ImageExporter`, which inserts a `MediaStore.Images` row with `RELATIVE_PATH = Pictures/Screenshots`, `IS_PENDING = 1`, `DATE_EXPIRES = now + 24h` (pending-entry TTL), writes the image, then publishes with `IS_PENDING = 0`, `DATE_EXPIRES = null`. Preview actions come through `ScreenshotActionsProvider` / `ScreenshotShelfViewProxy`. The only expiration in today's flow is the pending TTL, cleared on publish: **a published screenshot never expires.**

Relevant platform facts: `DATE_EXPIRES` (API 29) is read-only for apps and only meaningful for pending (typically 7 days) or trashed (typically 30 days) items; expired items are deleted automatically, typically at the next idle period. `IS_TRASHED` and the bulk consent requests (`createTrashRequest`/`createDeleteRequest`/`createWriteRequest`) are API 30; owners modify/delete their own media without consent, and SystemUI is the contributing owner of screenshots. No per-item backup-exclusion flag exists; exclusion is folder-level. No screenshot-specific key exists in `Settings.java` today, though scroll capture already reads a per-user `Settings.Secure` string key.

### Data model

A temporary screenshot is an ordinary `MediaStore.Images` row:

| Field | Permanent | Temporary (proposed) |
| --- | --- | --- |
| `RELATIVE_PATH` | `Pictures/Screenshots` | `Pictures/Temporary Screenshots` |
| `IS_PENDING` | 1 while writing → 0 | Same |
| `DATE_EXPIRES` | null after publish | Capture time + chosen duration (epoch seconds) |
| Temporary flag | absent / 0 | 1 (new internal column, see below) |
| `IS_TRASHED` | 0 | 0 until expiry transition |

**The temporary flag decision** is the central open design choice. Option A derives state from existing columns (temporary ≡ `DATE_EXPIRES != null AND IS_PENDING = 0 AND IS_TRASHED = 0`): no schema change, but the state machine is implicit and collides with any future published-item use of `DATE_EXPIRES`. Option B adds an explicit internal, non-public column (working name `is_temporary`): clear state, no collision, room for future policy, at the cost of a MediaProvider schema migration. This RFC recommends **Option B**, with A as the fallback if MediaProvider owners prefer zero schema change. Either way, the public read semantics of `DATE_EXPIRES` stay unchanged so galleries can display expiry with no new API, and the flag itself stays internal unless API review decides otherwise.

Today no caller can set expiry on publish at all: `FileUtils.computeDateExpires` strips caller-supplied `DATE_EXPIRES` and derives it only from `IS_PENDING`/`IS_TRASHED` toggles (unpending forces null), and `computeValuesFromData` clears expiry for any file whose name lacks the `.pending-`/`.trashed-` prefix, so a rescan would erase temporary state. Both must learn the temporary state provider-side. **Who may set expiry** must likewise be enforced in MediaProvider, not trusted from callers: only the item's owner package or a privileged system component may set/clear temporary state on a published item; expiry in the past is clamped/rejected (no instant-delete backdoor bypassing trash consent flows); duration bounds (1 hour to 30 days) are enforced provider-side.

### Lifecycle

```text
capture ──► pending (IS_PENDING=1, DATE_EXPIRES=+24h TTL)
              │ publish
              ├── permanent: IS_PENDING=0, DATE_EXPIRES=null ──► lives until manual delete
              └── temporary: IS_PENDING=0, DATE_EXPIRES=capture+duration, is_temporary=1
                        │
                        ├─ convert to permanent: clear flag+expiry, move to Pictures/Screenshots
                        ├─ change duration: update DATE_EXPIRES
                        ├─ manual delete: normal trash flow
                        └─ expiry passes ──► idle maintenance: IS_TRASHED=1,
                                             DATE_EXPIRES=now+trash grace
                                                  └─ grace passes ──► file + row deleted
```

Conversion uses existing mechanisms: updating `RELATIVE_PATH` moves the file, and the owner may update its own item without a consent dialog. Thumbnails and metadata stay attached to the same row, so gallery state survives conversion.

### Cleanup, clocks, and failure handling

- **No new scheduler, if validation holds.** Idle maintenance already deletes/extends expired pending/trashed items; this adds one transition (expired temporary → trash) to that pass, plus the provider state to identify those rows safely. `WorkManager` is an app-level Jetpack library, alarms do not survive reboot without re-registration, and a SystemUI job would duplicate what maintenance already does; they fit only the Phase 0 prototype.
- **Reboot:** expiry is a persisted epoch timestamp; nothing to re-register. First idle maintenance after boot handles anything that expired while off, subject to the long-offline safeguard.
- **Timezone changes have no effect** on expiry (epoch based), only on displayed times. Manual clock changes do affect wall-clock expiry: mirroring existing trash behavior, an item found expired by a large margin (idle maintenance already extends trashed items expired more than roughly a week, guarding against long-offline/clock-jump mass deletion) transitions to trash with full grace rather than purging, so a clock jump can never cause instant irreversible loss. Clock set backward merely delays expiry. `elapsedRealtime` anchoring was rejected for the stored deadline: it resets at reboot and cannot represent a multi-day deadline.

| Failure | Behavior |
| --- | --- |
| Idle maintenance cannot move/delete (I/O error, volume unmounted) | Leave row unchanged; retry next idle pass; log. Never block capture. |
| Item deleted by user before expiry | Row gone; maintenance query simply does not see it. |
| Item moved/renamed by another app | Row identity (`_ID`) unchanged; expiry still applies. The flag is the source of truth, not the folder. |
| Storage full during conversion move | Conversion fails atomically; item stays temporary with original expiry; user informed. |
| Feature disabled with temporary items pending | Convert all to permanent (clear flag+expiry) rather than deleting or stranding them. |
| Multiple users / work profile | Per-user MediaStore and setting; no cross-user expiry. Work-profile screenshot policy unchanged. |
| Edited copy | New item owned by the editor, permanent. Documented limitation. |
| Shared copy | Recipient's copy is outside device control; sharing does not change local expiry. |

### Lifecycle validation

The expiration lifecycle is the riskiest part of this proposal and is **not yet proven**. What exists today, verified in source (detail in [code analysis](../research/aosp-code-analysis.md#mediaprovider-maintenance-what-exists-vs-what-must-be-added)): `IdleService` runs `MediaProvider.onIdleMaintenance` as a periodic charging+idle job; `deleteOrExtendExpiredItems` deletes rows expired within the last week and extends older ones by renaming the file to embed a new expiry; trashing renames to `.trashed-<epoch>-<name>` with a 30-day expiry. What must be added: a published-temporary state that survives publish and rescan, and a maintenance branch that trashes expired temporary items instead of deleting/extending them.

Proposed transition, to be validated rather than assumed:

- **Identification (design decision):** maintenance selects only `is_temporary = 1 AND IS_PENDING = 0 AND IS_TRASHED = 0 AND DATE_EXPIRES < now` on mounted volumes. The flag — never folder path or a stray `DATE_EXPIRES` alone — identifies temporary items, so decoy published rows are untouched.
- **Metadata independent of filenames (design decision):** temporary state lives in provider database columns, not the `.pending-`/`.trashed-` filename conventions. Publish, rescan, move, and rename must preserve flag + expiry; `computeDateExpires`/`computeValuesFromData` must stop clearing them for flagged rows. Edited copies are new permanent items; untrashing returns an item as permanent with expiry cleared (no re-trash loop); restoring from backup does **not** guarantee temporary status (see [Security and privacy](#security-and-privacy)).
- **Atomicity (approach; exact ordering is an open question for owners):** re-check row state inside the maintenance transaction, then apply the existing trash update — rename to `.trashed-<epoch>-`, `IS_TRASHED = 1`, trash `DATE_EXPIRES`, clear flag — as one reconciled step. Any failure (rename error, process death, concurrent convert/delete) must leave the item either fully temporary-and-retryable or fully trashed, never row/file disagreeing past the next pass; exactly one of maintenance vs user action wins.
- **After transition:** normal trash retention applies (typically ~30 days) unless owners adopt the shortened grace in [open questions](#open-questions); purge is the existing mechanism.
- **Unavailable storage:** unmounted volumes are skipped and items stay temporary until the volume returns; full storage or I/O errors leave the row unchanged and retry next pass. Items expired beyond the safeguard window must not be silently renamed/extended like trashed items; they enter trash with full grace (policy decision for owners).

| Case | Required behaviour | Evidence needed |
| --- | --- | --- |
| Capture temporary, expire | Trash at/after expiry, recoverable in grace, then purge | Device test with `runIdleMaintenance` |
| Convert to permanent before expiry | Survives maintenance indefinitely | Integration test |
| Trash recovery (untrash) | Returns as permanent, expiry cleared, no re-trash loop | Device test |
| Reboot / device off past expiry | First idle pass trashes with grace; no instant purge | Device test |
| Clock jump forward/backward | Forward: trash with grace, never direct delete. Backward: delayed expiry only | Unit + device test |
| Storage unavailable / unmounted / full | Item stays temporary, retried next pass, never lost | Fault-injection test |
| Moved/renamed/edited by another app | Expiry follows the row; rescan preserves state; edited copy is permanent | Device test |
| Concurrent convert/delete during maintenance | Exactly one outcome wins; no double-trash, no lost file | Concurrency test |
| Decoy published row with past `DATE_EXPIRES`, no flag | Never touched by the temporary branch | Unit test |

### Component responsibilities

- **SystemUI** reads the default mode/duration at capture, passes mode to `ImageExporter` (temporary publish keeps `DATE_EXPIRES` and sets the flag instead of clearing expiry), and adds the mode chip to the preview actions; a chip tap updates the saved item as its owner. SystemUI owns no persistent state: the MediaStore row is the record.
- **MediaProvider** is the source of truth for temporary state, enforces owner/system-only expiry changes, preserves the state across publish/rescan, and performs the new expiry-to-trash transition in idle maintenance. This is the substantive, unvalidated platform change.
- **Settings** (app + provider keys, a real part of the scope, not an afterthought) writes per-user keys — proposed `Settings.Secure` `screenshot_storage_mode` (0 = permanent default, 1 = temporary) and `screenshot_temporary_duration_seconds` (3600 / 86400 / 604800 / 2592000, default 86400) — and shows the temporary count. No public `Settings` constant is required initially.
- **Gallery apps** need no changes; expiry badges and "Keep permanently" (via existing write-request consent or system-gallery privilege) are optional enhancements.

Rejected splits: a SystemUI-private database duplicates MediaProvider state and is invisible to galleries; a new system service is a whole lifecycle to run one periodic query maintenance already runs; app-level is the permission-heavy status quo. MediaProvider already owns media lifetime (pending TTL, trash purge); screenshot expiry is the same kind of lifetime and belongs in the same place, with SystemUI only expressing user intent at capture.

Rollout: behind a feature flag (aconfig) with permanent default, flag and bug ID agreed with reviewing code owners. The schema migration must be additive (new column, default 0) so rollback leaves permanent items untouched and temporary items become ordinary permanent files if the feature is removed — fail-safe by construction.

## Alternatives considered

| Alternative | Verdict |
| --- | --- |
| **Clipboard-only capture** (Windows/macOS/iOS model) | Complementary, not a substitute: nothing touches storage, but the screenshot is undiscoverable afterward, uneditable in gallery flows, and lost on clipboard overwrite; many temporary screenshots need to be found again within hours/days. The two compose: clipboard for minutes, temporary for hours-to-weeks, permanent for keepsakes. |
| **Third-party auto-deleters** (status quo) | Evidence *for* platform support, not a replacement: permission-heavy, OEM-kill-prone, Play policy limits (SnapFade's all-files access keeps it off the Play Store), each app inventing its own timers and failure modes. |
| **SystemUI-private registry** | Right for a Phase 0 UX prototype; wrong shipping architecture: galleries cannot see expiry, registry and MediaStore diverge on moves/deletes/data clears. |
| **Derived `DATE_EXPIRES` state** (no new column) | Viable fallback if owners reject a schema change; explicit internal column preferred. |
| **Hard delete at expiry** | Rejected as default: irreversible on any mistake and inconsistent with every other Android deletion path. Possible opt-in setting, open question. |
| **Ask on every capture** | Rejected on friction grounds. An "ask" mode could exist as a third default option — open question. |
| **Auto-archive instead of delete** (Google Photos) | Solves clutter, not retention: file, storage cost, cloud copy, and privacy exposure remain. |
| **Delete after sharing** (Samsung/Xiaomi) | Useful complement for one flow; no keep-for-a-week. Could be added later alongside timed expiry. |
| **General media expiration API** | Out of scope: public API surface, API Council review, CTS obligations, and abuse surface. Screenshot-scoped and internal first; generalize later only if owners want it. |

## Security and privacy

What the feature improves: retention (sensitive screenshots stop living on the device indefinitely), exposure window (less time visible to apps with photo access or anyone with the unlocked phone), and backup surface (a dedicated folder can be excluded by folder-based backup).

What it does not guarantee, stated plainly:

1. **Not secure erasure.** Expiry ultimately performs ordinary file deletion; on flash storage with wear leveling and TRIM, deleted data may remain physically recoverable for some time. No UI copy may claim "securely erased."
2. **Not exact timing.** Cleanup runs at idle maintenance; a "1 hour" screenshot may live somewhat longer if the device is in active use or powered off.
3. **Trash grace extends retention.** Expired items sit in trash, visible in gallery trash views, until purge — a deliberate accidental-loss trade-off. This RFC proposes a shortened grace for expired temporary items (7 days instead of the usual ~30, to be decided with owners); an opt-in "delete immediately at expiry" setting could serve the privacy-maximal case but adds a settings surface and a foot-gun, so it is an open question, not core scope.
4. **Cloud copies are unaffected; enforcement is local-only.** Expiry applies solely to the local MediaStore item. If the temporary folder is included in Google Photos or another backup, that copy remains unless the service honours folder exclusion — the dedicated folder makes exclusion *possible*, never guaranteed, and whether it is excluded by default is a Google Photos/OEM decision outside AOSP. Restoring a backup does not guarantee temporary status or the original expiry is restored; a restored item may come back permanent, and UX must never imply a temporary screenshot "disappears everywhere." Android Auto Backup covers app data directories, not `Pictures/`, so it is not a leak path.
5. **Copies escape expiry.** Sharing sends a copy; editing creates a new permanent item owned by the editor; any app with photo access can copy the file while it exists. Temporary state must never silently become permanent without the user understanding this — documented in UX copy where feasible.

Permission rules: only the owner or a privileged system component may change temporary state, enforced by MediaProvider. Third-party apps gain nothing: they cannot make media temporary, extend its life, or read the internal flag. `DATE_EXPIRES` stays readable as today; keeping the flag internal limits behavioral-metadata exposure. Non-owner gallery conversion goes through existing consent (`createWriteRequest`) or system-gallery privilege. No silent-deletion primitive is created: expiry needs user defaults or explicit taps, and trash grace makes it recoverable. This is a retention policy, not an anti-forensic tool.

## Performance

Negligible by construction: one settings read at capture, expiry+flag set on publish, one update plus same-volume move per chip tap, one aggregate query for the Settings count. Cleanup adds no alarms, jobs, or foreground service — the device is never woken to delete a screenshot, which is why timing is approximate: precision traded for zero battery cost. The maintenance query is bounded by `is_temporary = 1 AND DATE_EXPIRES < now`, so cost scales with expired items, not total media; overhead is one internal column per row, and net storage effect is negative.

## Compatibility

- Permanent mode is today's behavior; users and devices that never enable temporary mode are unaffected.
- Temporary screenshots are ordinary `MediaStore.Images` rows in a normal folder: existing galleries, photo pickers, and share targets work unchanged. Capture triggers, `ImageCapture`, scroll capture, edit/share intents, and the photo picker are untouched.
- OEM screenshot folders vary today (e.g. `DCIM/Screenshots` on some devices); whether the temporary collection is standardized as `Pictures/Temporary Screenshots` or placed relative to the OEM's screenshot location is an open question.
- Multi-user: setting and collection are per user, following MediaStore isolation.
- Rollback: disabling the feature converts pending temporary items to permanent rather than deleting them.

## Testing strategy

- **MediaProvider unit tests:** flag + `DATE_EXPIRES` set/clear by owner vs non-owner (must fail), duration bounds and past-expiry rejection, idle-maintenance transition temporary → trash → purge, clock-jump and long-offline safeguards, reboot persistence.
- **SystemUI tests:** mode chip state for both defaults, duration picker, conversion updates, preview dismissal leaves mode unchanged, TalkBack announcements.
- **Integration:** capture in each mode; verify folder, `DATE_EXPIRES`, gallery visibility; run idle maintenance (`MediaStore.runIdleMaintenance`) past expiry and verify trash transition; convert before expiry and verify survival. The [lifecycle validation](#lifecycle-validation) table is the minimum test set; the design should not be called validated until it passes on a device build.
- **Edge cases:** timezone change (no effect — epoch based), manual clock forward/backward, device off past expiry, storage full during move, item deleted/moved/edited/shared before expiry, user switch, feature disabled with pending temporary items.
- CTS only if public API semantics change; otherwise platform tests.

## Implementation and contribution path

Phased, each phase independently useful:

1. **Phase 0 — lifecycle validation first (not yet built or run):** the smallest end-to-end proof, one temporary screenshot through the whole sequence, before any UX prototype:
   - [ ] Publish a temporary screenshot; flag + expiry stored provider-side
   - [ ] Metadata survives rescan (and move/rename)
   - [ ] Item visible normally before expiry, expiry readable via `DATE_EXPIRES`
   - [ ] Trigger maintenance on demand (`runIdleMaintenance`), without waiting for the periodic job
   - [ ] Item transitions to trash — not deleted, not extended
   - [ ] Normal trash retention, then purge; untrash returns it permanent
   - [ ] A permanent screenshot alongside is completely unaffected
   
   This needs an AOSP build (roughly 400 GB disk / 64 GB RAM per official docs), so it is a deliberate step to take with maintainer signal or as an explicit proof of concept — not done, and no result is claimed. A SystemUI-fork or app-level UX prototype may follow to validate chip wording; neither is the shipping architecture.
2. **Phase 1 — platform core:** MediaProvider temporary flag + `DATE_EXPIRES` extension + idle-maintenance transition; SystemUI mode plumbing and preview chip; Settings UI. Behind a feature flag, default permanent.
3. **Phase 2 — polish:** gallery expiry badges, Settings count/manage entry, accessibility pass, platform tests.

There is no official AOSP RFC process for external feature proposals. The official paths are a feature request in Google Issue Tracker (source.android.com invites these, asking for the problem and design considerations, with a duplicate search over open *and closed* issues first) and Gerrit patches under the Individual CLA, reviewed by code owners who submit accepted changes themselves; since 2025 external patches target the public release branch (`android-latest-release`) and accepted changes are cherry-picked internally. The `android-platform` Google Group explicitly lists feature requests as off-topic, so it is not an RFC venue.

Filing outcome: a logged-in duplicate search (open and closed; temporary / expiring / auto-delete / ephemeral screenshot terms) found no equivalent request — the closest hit, issue 339818330, covered only delete-after-sharing and is closed as obsolete. The request was therefore filed under Android Public Tracker > Framework (component 192705; Media 898361 is the alternative if triage prefers) as [issue 600392166](https://issuetracker.google.com/issues/600392166), status New at filing. The form offered no feature-request type, so the metadata type shows Bug; the title states it is a feature request. Filed is not accepted, reviewed, or endorsed.

Realistic expectations: most platform features are developed internally. Acceptance odds are low even with a working patch, very low with an issue alone; rejection can be product-direction, not quality. The issue is still the only official channel and provides the bug ID any patch would reference. Treat a prototype as a proof of concept unless maintainers signal interest. Re-verify exact `main`/`android-latest-release` state before any patch (see [code analysis](../research/aosp-code-analysis.md)).

## Open questions

1. **Temporary flag representation.** Explicit internal column (recommended) vs deriving state from `DATE_EXPIRES`? A MediaProvider-owner decision.
2. **Trash grace** for expired temporary items: standard ~30 days, shortened (proposed 7), or configurable? Opt-in "delete immediately at expiry" setting?
3. **Duration set.** Is 1 hour the right minimum given idle-maintenance granularity? Is 30 days the right maximum? Custom durations?
4. **Settings placement and naming.** Settings → System → Screenshots is proposed, but AOSP has no screenshot settings screen today; owners may prefer Accessibility, Gestures, or Display. "Temporary screenshots" vs "Auto-delete screenshots"?
5. **Temporary collection path.** Standardize `Pictures/Temporary Screenshots`, or relative to each OEM's screenshot folder?
6. **Cloud backup defaults.** Should Google Photos / OEM galleries exclude the temporary folder by default? AOSP cannot decide this for GMS apps, but the privacy value depends on it.
7. **Gallery conversion.** "Keep permanently" via write-request consent for non-owner galleries, or SystemUI/Settings/system-gallery only?
8. **Public API.** Stay internal and screenshot-scoped, or eventually expose expiring media to apps (API Council review, CTS)? This RFC recommends internal first.
9. **"Ask every time"** as a third default mode for users who want a conscious choice per capture?
10. **Delete-after-sharing** as a complementary setting in the same feature, or keep scope to timed expiry?
11. **Expiry reminders:** optional notification before long-duration expiry, or strictly no notifications?
12. **Edited copies:** any UX signal that editing a temporary screenshot creates a permanent copy, or documentation only?

## References

- AOSP SystemUI screenshot source: <https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/packages/SystemUI/src/com/android/systemui/screenshot/ImageExporter.java>
- MediaStore columns (`DATE_EXPIRES`, `IS_PENDING`, `IS_TRASHED`): <https://developer.android.com/reference/android/provider/MediaStore.MediaColumns>
- MediaProvider overview: <https://source.android.com/docs/core/media/media-provider>
- Scoped storage: <https://source.android.com/docs/core/storage/scoped>
- Reporting bugs / feature requests: <https://source.android.com/docs/setup/contribute/report-bugs>
- Submitting patches: <https://source.android.com/docs/setup/contribute/submit-patches>
- Supporting research: [aosp-code-analysis.md](../research/aosp-code-analysis.md), [existing-implementations.md](../research/existing-implementations.md)
- Filed feature request: <https://issuetracker.google.com/issues/600392166>
