# Architecture

## Component map

```text
┌─────────────────────────────────────────────────────────────────┐
│ Settings app                                                    │
│  Screenshot storage: Permanent / Temporary + duration           │
│  writes per-user Settings.Secure keys                           │
└──────────────────────────────┬──────────────────────────────────┘
                               │ setting
┌──────────────────────────────▼──────────────────────────────────┐
│ SystemUI  frameworks/base/packages/SystemUI                     │
│  TakeScreenshotExecutor → ScreenshotController (per display)    │
│    ImageCapture        bitmap capture (unchanged)               │
│    ImageExporter       insert + publish (mode-aware: path,      │
│                        DATE_EXPIRES, temporary flag)            │
│    ScreenshotActionsProvider / ScreenshotShelfViewProxy         │
│                        preview actions + new mode chip          │
└──────────────────────────────┬──────────────────────────────────┘
                               │ MediaStore insert/update (owner)
┌──────────────────────────────▼──────────────────────────────────┐
│ MediaProvider  packages/providers/MediaProvider                 │
│  MediaStore database: rows, DATE_EXPIRES, IS_TRASHED,           │
│                       is_temporary (proposed internal column)   │
│  Idle maintenance: expired temporary → trash → purge            │
│  Permission enforcement: owner/system only for expiry changes   │
└──────────────────────────────┬──────────────────────────────────┘
                               │ ordinary MediaStore rows
┌──────────────────────────────▼──────────────────────────────────┐
│ Gallery / photo picker / share targets                          │
│  No changes required. Optional: expiry badge from DATE_EXPIRES  │
└─────────────────────────────────────────────────────────────────┘
```

## Responsibilities

### SystemUI

- Reads default mode + duration at capture time.
- Passes mode to `ImageExporter`; preview chip reflects and can change the saved item's mode.
- Owns no persistent state of its own: the MediaStore row is the record. SystemUI process death loses nothing.

### MediaProvider

- Source of truth for temporary state and expiry.
- Enforces who may set/clear expiry (owner or privileged system).
- Performs expiry transitions in idle maintenance, alongside existing pending/trashed purge.
- Applies long-offline/clock-jump safeguards.

### Settings

- Per-user default mode and duration; count of temporary screenshots; entry point to manage them.
- No screenshot logic beyond writing keys and querying MediaStore for the count.

### Gallery apps

- Unchanged contract: temporary screenshots are normal images in `Pictures/Temporary Screenshots`.
- Optional enhancement: read public `DATE_EXPIRES` to badge items ("Expires in 3h") and offer "Keep permanently" (which, for a non-owner gallery, needs the existing consent/write-request flow or a system-gallery privilege — an open question).

## Why this split

The alternative splits were rejected for concrete reasons (full analysis in [alternatives](alternatives.md)):

- **SystemUI-private database:** duplicates MediaProvider state, invisible to galleries, orphaned by moves and data clears.
- **New system service:** a whole service lifecycle to run one periodic query that idle maintenance already runs.
- **App-level (status quo):** permission-heavy and unreliable under OEM background limits — the problem being solved.

MediaProvider already owns media lifetime (pending TTL, trash purge). Screenshot expiry is the same kind of lifetime, so it belongs in the same place, with SystemUI only expressing user intent at capture.

## Data flow: capture to expiry

1. User captures; `ScreenshotController` obtains bitmap via `ImageCapture`.
2. `ImageExporter` inserts pending row; writes image and EXIF.
3. Publish: permanent clears `DATE_EXPIRES`; temporary sets `DATE_EXPIRES = capture + duration`, temporary flag, temporary folder path.
4. Preview shelf shows mode chip; optional tap converts the item (owner update: path + expiry + flag).
5. Time passes; device idles; MediaProvider maintenance finds `is_temporary = 1 AND DATE_EXPIRES < now`, sets `IS_TRASHED = 1` and a trash `DATE_EXPIRES`.
6. Trash grace passes; existing purge deletes file and row.

## Version and rollout considerations

- Behind a feature flag (aconfig) with permanent default; flag and bug ID agreed with reviewing code owners, per AOSP contribution practice.
- MediaProvider schema migration must be additive (new column, default 0) so downgrade/rollback leaves permanent items untouched and temporary items become ordinary permanent files if the feature is removed — fail-safe by construction.
- No public API change in the core proposal; if owners want app-visible semantics later, that is a separate API Council discussion.
