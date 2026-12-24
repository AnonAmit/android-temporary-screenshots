# Technical Design

This document describes the recommended design. Current-state facts are verified in [AOSP code analysis](../research/aosp-code-analysis.md); anything not yet in Android is marked as proposed.

## Design principles

1. Reuse MediaStore/MediaProvider expiry machinery; do not build a parallel tracker.
2. No new service, job, alarm, or foreground process. Cleanup rides idle maintenance.
3. Permanent behavior unchanged; temporary is strictly opt-in.
4. State lives in MediaProvider's database, so reboot, process death, and SystemUI restarts are non-events.
5. Fail safe: every ambiguous failure resolves toward keeping the file, not deleting it.

## Current state (verified)

- SystemUI's `ImageExporter` inserts into `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` with `RELATIVE_PATH = Pictures/Screenshots`, `IS_PENDING = 1`, and `DATE_EXPIRES = capture + 24h` (pending-entry TTL), writes the bitmap, then publishes with `IS_PENDING = 0` and `DATE_EXPIRES = null`.
- `DATE_EXPIRES` (API 29) is documented as read-only for apps, meaningful only with `IS_PENDING` (typically 7 days) or `IS_TRASHED` (typically 30 days). Expired items are deleted automatically, typically at the next idle period.
- `IS_TRASHED` (API 30) items are retained until `DATE_EXPIRES`, then purged by MediaProvider idle maintenance.
- Apps can delete/trash their own media without consent; other apps' media requires user consent (`createTrashRequest`/`createDeleteRequest`), `MANAGE_MEDIA`, or all-files access. SystemUI is the contributing owner of screenshots.

## Proposed data model

A temporary screenshot is an ordinary `MediaStore.Images` row with:

| Field | Permanent | Temporary (proposed) |
| --- | --- | --- |
| `RELATIVE_PATH` | `Pictures/Screenshots` | `Pictures/Temporary Screenshots` |
| `IS_PENDING` | 1 while writing → 0 | Same |
| `DATE_EXPIRES` | null after publish | Capture time + chosen duration (epoch seconds) |
| Temporary flag | absent / 0 | 1 (new internal column, see below) |
| `IS_TRASHED` | 0 | 0 until expiry transition |

### The temporary flag decision

Two ways to represent "published but expiring":

**Option A — derive from existing columns.** Temporary ≡ `DATE_EXPIRES != null AND IS_PENDING = 0 AND IS_TRASHED = 0`. No schema change. But the state is implicit: any future feature that sets `DATE_EXPIRES` on published items collides with screenshot expiry, and idle maintenance must distinguish "delete now" (pending/trash semantics) from "move to trash" (temporary semantics) based solely on column combination.

**Option B — explicit internal column (recommended).** A new non-public column (working name `is_temporary`) in MediaProvider's schema. Clear state machine, no collision with other `DATE_EXPIRES` uses, room for future policy (e.g. different grace). Cost: schema migration in MediaProvider and an internal API between SystemUI and the provider. Because the column is not public API, it should not require public API Council review, though code owners may still require design review; gallery apps do not need it, since expiry display can use the already-public `DATE_EXPIRES`.

This RFC recommends **Option B**, with Option A as the fallback if MediaProvider owners prefer zero schema change.

### Who may set expiry

MediaProvider must enforce, in the provider process:

- Only the item's owner package or a privileged system component may set/clear the temporary flag and `DATE_EXPIRES` on a published item.
- Setting expiry in the past is clamped/rejected (no instant-delete backdoor bypassing trash consent flows).
- Duration bounds (proposed: 1 hour to 30 days for screenshots) enforced provider-side if the mechanism is screenshot-scoped, so a buggy or malicious owner cannot create effectively-permanent "temporary" items or sub-minute deletions.

## Lifecycle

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

Conversion uses existing mechanisms: updating `RELATIVE_PATH` moves the file; the owner may update its own item without a consent dialog. Thumbnails and metadata stay attached to the same row, so gallery state (favorites, etc.) survives conversion.

## Cleanup scheduling

- **No new scheduler.** MediaProvider idle maintenance already deletes expired pending/trashed items, typically at the next idle period. The proposal adds one transition (expired temporary → trash) to that pass.
- **Reboot:** expiry is a persisted epoch timestamp; nothing to re-register. First idle maintenance after boot handles anything that expired while off, subject to the long-offline safeguard below.
- **Exactness:** deliberately approximate. Durations are therefore 1 hour minimum, and UX copy says "deleted after," not "deleted at."
- **WorkManager/AlarmManager/JobScheduler** are the wrong layer here: WorkManager is an app-level Jetpack library, alarms do not survive reboot without re-registration, and a SystemUI job would duplicate what idle maintenance already does. They are appropriate only for the Phase 0 prototype.

## Clock, timezone, and calendar edge cases

- `DATE_EXPIRES` is epoch seconds: timezone changes have **no effect** on expiry, only on displayed times.
- Manual clock changes do affect wall-clock expiry. Mitigations, mirroring existing trash behavior:
  - If an item is found expired by a large margin (existing idle maintenance already extends trashed items expired more than roughly a week, guarding against long-offline/clock-jump mass deletion), apply the same safeguard: transition to trash with full grace rather than purging, so a clock jump can never cause instant irreversible loss.
  - Clock set backward merely delays expiry; acceptable.
- `elapsedRealtime` anchoring was considered and rejected for the stored deadline: it resets at reboot and cannot represent a multi-day deadline. Wall-clock epoch is the only persistent representation; the trash grace is the safety net.

## Failure handling

| Failure | Behavior |
| --- | --- |
| Idle maintenance cannot delete/move (I/O error, volume unmounted) | Leave row unchanged; retry next idle pass; log. Never block capture. |
| Item deleted by user before expiry | Row gone; maintenance query simply does not see it. |
| Item moved/renamed by another app | Row identity (`_ID`) unchanged; expiry still applies. Folder is organizational, not the source of truth — the flag is. |
| Storage full during conversion move | Conversion fails atomically; item stays temporary with original expiry; user informed via preview/settings error. |
| Feature disabled with temporary items pending | Convert all to permanent (clear flag+expiry) rather than deleting or stranding them. |
| Multiple users / work profile | Per-user MediaStore and setting; no cross-user expiry. |
| Edited copy | New item owned by editor, permanent. Documented limitation; see [security and privacy](security-and-privacy.md). |
| Shared copy | Recipient's copy is outside device control; sharing does not change local expiry. |

## Settings storage

Proposed per-user keys in `Settings.Secure` (precedent: scroll capture reads a `Settings.Secure` key directly; no screenshot key exists in `Settings.java` today):

- `screenshot_storage_mode`: 0 = permanent (default), 1 = temporary
- `screenshot_temporary_duration_seconds`: one of 3600 / 86400 / 604800 / 2592000 (default 86400)

Whether these get public `Settings` constants is an API-review question; the proposal works with internal keys read by SystemUI and written by the Settings app.

## What does not change

Capture triggers, `ImageCapture`, scroll capture, edit/share intents, photo picker, and permanent-screenshot storage are untouched. Gallery apps need no changes; expiry badges are optional progressive enhancement using public `DATE_EXPIRES`.
