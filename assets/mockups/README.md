# Conceptual Mockups

> **These are conceptual design mockups, not screenshots of Android.** The feature described in this repository does not exist in Android today. Mockups illustrate the proposed interaction from [docs/user-experience.md](../../docs/user-experience.md) and must not be presented as existing functionality.

## Mockups

<p>
  <img src="01-capture-preview.png" alt="Conceptual mockup: screenshot preview with Temporary, Keep, Share, and Edit actions" width="240">
  <img src="02-settings.png" alt="Conceptual mockup: Screenshots settings with permanent and temporary modes" width="240">
  <img src="03-temporary-collection.png" alt="Conceptual mockup: Temporary screenshots collection with expiry labels" width="240">
</p>

### 01-capture-preview.png — Screenshot preview with mode chip

The existing screenshot preview (shelf) after capture: thumbnail with Edit and Share actions, plus the proposed mode chip. Two states should be shown or described: default-permanent with a "Temporary" chip, and default-temporary with a "Temporary · 24h" chip. Tapping the chip opens the duration picker (1 hour / 24 hours / 7 days / 30 days) or "Keep permanently."

### 02-settings.png — Screenshot storage settings

Proposed Settings screen (Settings → System → Screenshots): "Screenshot storage" choice (Permanent / Temporary), "Delete temporary after" duration selector visible when Temporary is chosen, and a "Temporary screenshots" row showing the current count and next expiry.

### 03-temporary-collection.png — Temporary Screenshots album

The dedicated Temporary Screenshots album in a gallery app: grid of temporary screenshots, each badged with time remaining (e.g. "Expires in 3h", "Expires tomorrow"), with a "Keep permanently" action available per item.

## Design notes for whoever renders these

- Material 3 styling, consistent with current Android SystemUI/Settings.
- Mode chip: clock icon **plus text label** (never icon-only), at preview-action size.
- Expiry badges: text, not color alone (accessibility).
- Copy must say "deleted after 24 hours," never an exact time or secure-erasure claim.
- No real personal screenshots, names, or account data in mockup content; use generic placeholder imagery.
