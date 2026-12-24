# Security and Privacy

Temporary screenshots exist largely because screenshots contain sensitive material. This document is deliberately honest about what the feature does and does not protect.

## What the feature improves

- **Retention:** sensitive screenshots (OTPs, balances, chats, codes) stop living on the device indefinitely by default.
- **Exposure window:** less time visible to apps with photo access, to anyone with the unlocked phone, and in gallery browsing.
- **Backup surface:** a dedicated `Pictures/Temporary Screenshots` folder can be excluded by folder-based backup, unlike items mixed into `Pictures/Screenshots`.

## What it does not guarantee

1. **Not secure erasure.** Expiry ultimately performs ordinary file deletion. On flash storage with wear leveling and TRIM, deleted data may remain physically recoverable for some time. No UI copy may claim "securely erased" or equivalent.
2. **Not exact timing.** Cleanup runs in MediaProvider idle maintenance, typically at the next idle period after expiry. A "1 hour" screenshot may live somewhat longer, especially if the device is in active use or powered off. Copy must say "deleted after."
3. **Trash grace extends retention.** Expired items sit in trash (visible in gallery trash views) until purge. This is a deliberate accidental-loss trade-off; see below.
4. **Cloud copies are unaffected.** If the temporary folder is included in Google Photos or another backup, the cloud copy survives local expiry. The platform cannot delete third-party cloud copies.
5. **Copies escape expiry.** Sharing sends a copy; editing creates a new permanent item owned by the editor; another app with photo access can copy the file while it exists. Expiry governs the original MediaStore item only.

## Trash-first vs hard delete

| | Trash-first (recommended default) | Hard delete at expiry |
| --- | --- | --- |
| Accidental timer / wrong default | Recoverable during grace | Permanent loss |
| Sensitive content | Retained in trash, browsable | Gone at expiry (subject to erasure caveat) |
| User mental model | Matches existing delete behavior | Surprising vs every other deletion on Android |

Recommendation: trash-first, with a **shortened grace for expired temporary items** (proposed 7 days instead of the usual ~30, to be decided with owners) and clear documentation. A user setting "delete immediately when temporary screenshots expire" could serve the privacy-maximal case, but adds a settings surface and a foot-gun; it is an open question, not core scope.

## Permission and ownership rules

- Only the item's owner (SystemUI for screenshots) or a privileged system component may set, clear, or change temporary state and expiry. MediaProvider enforces this; caller claims are not trusted.
- Third-party apps gain **no new capability**: they cannot make media temporary, extend a temporary item's life, or read the internal temporary flag. `DATE_EXPIRES` remains readable as today for apps with media access; expiry time is low-sensitivity metadata comparable to `DATE_ADDED`.
- Conversion by non-owner gallery apps, if offered, must go through existing consent mechanisms (`createWriteRequest`) or system-gallery privilege — never silent write access to another owner's item.
- No new app permissions are introduced.

## Backup and sync

- Android Auto Backup covers app data directories, not shared-storage `Pictures/` folders, so it is not a leak path for screenshots.
- Google Photos backs up device folders the user selects (or all folders, if so configured). Whether `Temporary Screenshots` is excluded by default is a Google Photos/OEM decision outside AOSP; this proposal flags it as an open question and recommends exclusion-by-default wherever the platform or gallery controls the default.
- Device-to-device transfer and OEM cloud galleries have their own folder rules; the dedicated folder at least makes exclusion *possible* everywhere, which mixed storage does not.

## Abuse and misuse considerations

- **Malware hiding evidence:** an app cannot use this feature on media it does not own, and screenshot expiry requires user-configured defaults or explicit taps, so the feature does not create a silent-deletion primitive for third parties.
- **Coercion/social engineering:** "set your screenshots to delete" is no more abusable than existing delete flows; trash grace actually makes expiry *more* recoverable than manual permanent deletion.
- **Forensic expectations:** investigators and users alike must understand expiry + trash + ordinary deletion is a retention policy, not an anti-forensic tool.

## Privacy of the metadata itself

That a screenshot was temporary, and when it expires, is behavioral metadata. It is visible to apps with media access via `DATE_EXPIRES` and folder path. This is comparable to existing `DATE_ADDED`/bucket exposure and is accepted in this design; keeping the temporary flag internal (not public API) limits further exposure.
