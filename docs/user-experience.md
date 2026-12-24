# User Experience

Conceptual design only. Nothing described here exists in Android today. Conceptual mockups — `01-capture-preview.png` (preview with mode chip), `02-settings.png` (storage settings), and `03-temporary-collection.png` (temporary album with expiry badges) — are described in [assets/mockups](../assets/mockups/README.md) and must not be presented as real Android UI.

## Design constraints

- **Zero added friction by default.** Permanent is the factory default; a user who never opens the setting sees today's experience exactly.
- **One tap to deviate.** Changing one screenshot's mode must not require opening Settings or a gallery.
- **No modal decisions at capture.** The preview is glanceable and dismissible; ignoring it must always be safe.
- **Honest copy.** "Deleted after 24 hours," never an exact-time or secure-erasure promise.
- **Material 3, accessibility-first:** chips with icon + text label (never icon-only for a destructive-adjacent action), TalkBack announcements of mode and expiry, large enough touch targets, works one-handed at the bottom of the screen where the preview already lives.

## Capture flow

The existing screenshot preview (shelf) shows the thumbnail with actions such as Edit and Share. This proposal adds one mode chip:

**Default = Permanent**

```text
[ thumbnail ]   [ Edit ]  [ Share ]  [ ◷ Temporary ]
```

Tapping **Temporary** opens a compact duration sheet: `1 hour · 24 hours · 7 days · 30 days`. Choosing one converts this screenshot and the chip updates to `◷ Temporary · 24h`. Dismissing the preview without tapping keeps it permanent.

**Default = Temporary (24 hours)**

```text
[ thumbnail ]   [ Edit ]  [ Share ]  [ ◷ Temporary · 24h ]
```

The screenshot is already temporary; the chip is informational. Tapping it offers **Keep permanently** and the duration options. Dismissing keeps it temporary — which is why the chip must be visible, not hidden in a menu: the user should never be surprised that a screenshot will expire.

Why not ask "Temporary or Permanent?" after every capture? Because it taxes every screenshot, including ones the user does not care about, and interruptive prompts get dismissed reflexively — producing exactly the accidental-permanent and accidental-temporary outcomes the feature exists to prevent. A configured default plus one-tap override respects both the frequent and the occasional case.

## Settings

Proposed placement: Settings → System → Screenshots (AOSP has no screenshot settings screen today; placement is an open question).

```text
Screenshots
  Screenshot storage        Permanent / Temporary
  Delete temporary after    1 hour / 24 hours / 7 days / 30 days
                            (visible when Temporary is selected)
  Temporary screenshots     12 · expires next in 3 hours   >
```

The last row opens the temporary album in the gallery for bulk review, conversion, or deletion.

## Finding and managing temporary screenshots

- They live in their own album, **Temporary Screenshots**, in any gallery — no new app or viewer.
- Gallery apps can badge each item with time remaining using the existing public `DATE_EXPIRES` column ("Expires tomorrow"). This is progressive enhancement; without it, the album name still communicates intent.
- **Keep permanently** from the preview chip, the settings entry, or (with appropriate consent flow) the gallery.
- Manual delete and trash behave exactly as for any image.

## Accidental-deletion prevention

1. Permanent default; temporary only by explicit setting or explicit per-shot choice.
2. Mode always visible on the preview chip when temporary.
3. Expiry moves to **trash**, not immediate deletion — recoverable during the grace period.
4. Clock-jump/long-offline safeguard in idle maintenance prevents mass expiry surprises.
5. Durations start at 1 hour; no "delete in 1 minute" foot-gun, which idle-maintenance timing could not honor precisely anyway.

## Notifications

None by default — neither at capture (the chip covers it) nor at expiry (a notification per expired screenshot would be spam, and the trash grace is the recovery path). An optional "remind me before expiry" for long durations is listed as an open question, not core scope.

## Accessibility

- Chip label includes mode and duration as text; TalkBack announces "Screenshot saved, temporary, will be deleted after 24 hours" / "Screenshot saved" for permanent.
- Duration sheet is a standard list with radio semantics.
- Expiry badges must not rely on color alone.
- All actions reachable with switch access and one-handed; no swipe-only gestures for conversion or deletion.
