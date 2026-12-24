# Android Temporary & Permanent Screenshot Storage

A technical proposal for introducing **temporary and permanent screenshot storage modes** to Android, so a screenshot can carry a lifetime chosen at capture time instead of living in the gallery forever until it is deleted by hand.

**Author:** [AnonAmit](https://github.com/AnonAmit)
**Status:** Proposal / RFC, filed as [Issue Tracker 600392166](https://issuetracker.google.com/issues/600392166) (Framework, status New at filing). Nothing here is implemented in Android or endorsed by Google; filed is not accepted. This repository documents research and a design; it is not Android source code.

## The problem

Most screenshots are not keepsakes. OTP and verification screens, payment confirmations, a Wi-Fi password, directions, a meme sent to a friend, a one-time reference — these are captured for minutes or days, then forgotten. Today every screenshot Android saves is a permanent file in `Pictures/Screenshots`. There is no native way to say, at capture time, "keep this for a day, then delete it." The result is a gallery full of stale, sometimes sensitive, images that users must clean up manually — if they ever do.

## The proposal in one paragraph

Add two storage modes. **Permanent** is exactly today's behavior, and stays the default. **Temporary** saves the screenshot to a dedicated `Pictures/Temporary Screenshots` collection with an expiration time (1 hour, 24 hours, 7 days, or 30 days); when it expires, the platform moves it to trash automatically, from where the existing trash purge eventually deletes it. The user picks a default mode in Settings, and can override it for a single screenshot with one extra tap on the existing screenshot preview. A temporary screenshot can be converted to permanent at any time before it expires. The design aims to reuse machinery Android already has — MediaStore's `DATE_EXPIRES`, `IS_TRASHED`, and MediaProvider idle maintenance — instead of inventing a parallel storage system, but that lifecycle is **promising, not proven**: today's maintenance deletes or extends expired pending/trashed items, so published temporary items need a new provider state and transition that do not exist yet. Temporary also does not guarantee disappearance everywhere: the dedicated folder makes backup exclusion possible, not guaranteed, and copies already synced to cloud services survive local expiry.

Full design: [proposals/temporary-screenshot-storage.md](proposals/temporary-screenshot-storage.md)

## Conceptual mockups

Conceptual designs only — this feature does not exist in Android today.

<p>
  <img src="assets/mockups/01-capture-preview.png" alt="Conceptual mockup: screenshot preview with Temporary, Keep, Share, and Edit actions" width="240">
  <img src="assets/mockups/02-settings.png" alt="Conceptual mockup: Screenshots settings with permanent and temporary modes" width="240">
  <img src="assets/mockups/03-temporary-collection.png" alt="Conceptual mockup: Temporary screenshots collection with expiry labels" width="240">
</p>

## Is this a new idea?

No, and this proposal does not claim it is. Third-party apps already implement timed screenshot deletion — for example [Mark – Auto Screenshot Deleter](https://play.google.com/store/apps/details?id=com.markOne.ss_app), Pinshot, and Shots — and Samsung and Xiaomi ship "delete after sharing" options. Desktop systems solve the same problem differently, with clipboard-only capture. What does not exist is **native platform support**: every third-party implementation needs overlay, storage, notification, or battery-exemption permissions, depends on staying alive in the background, and breaks under aggressive OEM background killing. Only the platform can do this reliably, without extra permissions, and with correct behavior across reboot, users, and gallery apps. The comparison is documented in [research/existing-implementations.md](research/existing-implementations.md).

## Key research findings

Verified against AOSP source and official documentation in December 2026; details and citations in [research/aosp-code-analysis.md](research/aosp-code-analysis.md).

- Screenshots are captured and saved by **SystemUI** (`frameworks/base/packages/SystemUI/src/com/android/systemui/screenshot/`). `ImageExporter` inserts into `MediaStore.Images` with `RELATIVE_PATH = Pictures/Screenshots`, `IS_PENDING = 1` while writing, then publishes by clearing `IS_PENDING` and `DATE_EXPIRES`. There is no expiration for a published screenshot — the proposed feature is, mechanically, keeping a user-chosen `DATE_EXPIRES` on publish for temporary screenshots.
- MediaStore already has an expiration column, `DATE_EXPIRES`, but today it is **read-only for apps** and only meaningful for pending (typically 7 days) and trashed (typically 30 days) items. MediaProvider idle maintenance deletes expired items, typically at the next idle period. Reusing this machinery is the core of the [technical design](proposals/temporary-screenshot-storage.md#technical-design).
- There is no screenshot-specific key in `Settings.java` today; a default-mode setting would be new.
- There is no official AOSP RFC process for external feature proposals. The official code-less path is a feature request in the Google Issue Tracker; code goes through Gerrit with code-owner review.

## Technical feasibility

Feasible in principle across SystemUI, MediaProvider, and Settings (gallery support optional), with no new service — subject to validating the new MediaProvider expiration lifecycle, which is the main unproven piece:

| Component | Change |
| --- | --- |
| SystemUI (`frameworks/base/packages/SystemUI`) | Preview action to choose/override mode; pass mode + duration to `ImageExporter`; read the default-mode setting |
| MediaProvider (`packages/providers/MediaProvider`) | New published-temporary state preserved across publish/rescan; new idle-maintenance branch moves expired temporary items to trash instead of today's delete-or-extend handling — **not yet validated** |
| Settings app / SettingsProvider | Default mode + duration setting (per user) |
| Gallery apps (optional) | Show expiry using the already-public `DATE_EXPIRES` column |

The main open design questions — whether the temporary flag needs a new column, how cloud backup of the temporary folder is handled, and whether expiry should trash or hard-delete — are analyzed in the RFC's [alternatives](proposals/temporary-screenshot-storage.md#alternatives-considered), [security and privacy](proposals/temporary-screenshot-storage.md#security-and-privacy), and [open questions](proposals/temporary-screenshot-storage.md#open-questions) sections.

## Repository structure

- [proposals/temporary-screenshot-storage.md](proposals/temporary-screenshot-storage.md) — the RFC: motivation, proposed behavior, technical design, alternatives, security and privacy, performance, testing, open questions
- [research/aosp-code-analysis.md](research/aosp-code-analysis.md) — how screenshots work in AOSP today, with source links
- [research/existing-implementations.md](research/existing-implementations.md) — Mark, Pinshot, Shots, SnapFade, OEMs, ROMs, other OSes
- [assets/mockups/](assets/mockups/README.md) — conceptual UI mockups only (not real Android UI)

## Status and next steps

1. ✅ Research: AOSP code, MediaStore machinery, existing implementations
2. ✅ This RFC
3. ✅ Published publicly under the author's GitHub account
4. ✅ Feature request filed in the Google Issue Tracker (Framework component 192705) after a logged-in duplicate search (open and closed) found no equivalent request — the closest hit, issue 339818330, covered only delete-after-sharing and is closed as obsolete. Filed as [issue 600392166](https://issuetracker.google.com/issues/600392166), status New at filing; the form offered no feature-request type, so the metadata type shows Bug while the title states it is a feature request. Filed is not accepted, reviewed, or endorsed.
5. ⏳ Validate the MediaProvider expiration lifecycle (published-temporary → trash transition, failure cases, tests) before any prototype; prototype only if there is maintainer interest, or as a standalone proof of concept in a fork

## License

[Apache License 2.0](LICENSE). This is a proposal document set, not affiliated with Google or the Android Open Source Project. "Android" is a trademark of Google LLC.
