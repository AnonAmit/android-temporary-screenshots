# Android Temporary & Permanent Screenshot Storage

A technical proposal for introducing **temporary and permanent screenshot storage modes** to Android, so a screenshot can carry a lifetime chosen at capture time instead of living in the gallery forever until it is deleted by hand.

**Author:** [AnonAmit](https://github.com/AnonAmit)
**Status:** Proposal / RFC. Nothing here is implemented in Android, submitted to AOSP, or endorsed by Google or the Android project. This repository documents research and a design; it is not Android source code.

## The problem

Most screenshots are not keepsakes. OTP and verification screens, payment confirmations, a Wi-Fi password, directions, a meme sent to a friend, a one-time reference — these are captured for minutes or days, then forgotten. Today every screenshot Android saves is a permanent file in `Pictures/Screenshots`. There is no native way to say, at capture time, "keep this for a day, then delete it." The result is a gallery full of stale, sometimes sensitive, images that users must clean up manually — if they ever do.

## The proposal in one paragraph

Add two storage modes. **Permanent** is exactly today's behavior. **Temporary** saves the screenshot to a dedicated `Pictures/Temporary Screenshots` collection with an expiration time (1 hour, 24 hours, 7 days, or 30 days); when it expires, the platform moves it to trash automatically, from where the existing trash purge eventually deletes it. The user picks a default mode in Settings, and can override it for a single screenshot with one extra tap on the existing screenshot preview. A temporary screenshot can be converted to permanent at any time before it expires. The design deliberately reuses machinery Android already has — MediaStore's `DATE_EXPIRES`, `IS_TRASHED`, and MediaProvider idle maintenance — instead of inventing a parallel storage system.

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

## Research findings (summary)

Verified against AOSP source and official documentation in December 2026; details and citations in [research/](research/).

- Screenshots are captured and saved by **SystemUI** (`frameworks/base/packages/SystemUI/src/com/android/systemui/screenshot/`). `ImageExporter` inserts into `MediaStore.Images` with `RELATIVE_PATH = Pictures/Screenshots`, `IS_PENDING = 1` while writing, then publishes by clearing `IS_PENDING` and `DATE_EXPIRES`. There is no expiration for a published screenshot.
- MediaStore already has an expiration column, `DATE_EXPIRES`, but today it is **read-only for apps** and only meaningful for pending (typically 7 days) and trashed (typically 30 days) items. MediaProvider idle maintenance deletes expired items, typically at the next idle period. Reusing this machinery is the core of the technical design — see [docs/technical-design.md](docs/technical-design.md).
- There is no screenshot-specific key in `Settings.java` today; a default-mode setting would be new.
- No equivalent AOSP feature request was found in public search of the Google Issue Tracker (with the caveat that this was public web search, not a logged-in tracker search). See [research/issue-tracker-research.md](research/issue-tracker-research.md).
- There is no official AOSP RFC process for external feature proposals. The official code-less path is a feature request in the Google Issue Tracker; code goes through Gerrit with code-owner review. See [docs/open-questions.md](docs/open-questions.md) for the realistic path.

## Technical feasibility

Feasible with changes concentrated in two existing components, no new service:

| Component | Change |
| --- | --- |
| SystemUI (`frameworks/base/packages/SystemUI`) | Preview action to choose/override mode; pass mode + duration to `ImageExporter`; read the default-mode setting |
| MediaProvider (`packages/providers/MediaProvider`) | Allow `DATE_EXPIRES` on a published item flagged temporary; idle maintenance moves expired temporary items to trash |
| Settings app / SettingsProvider | Default mode + duration setting (per user) |
| Gallery apps (optional) | Show expiry using the already-public `DATE_EXPIRES` column |

The main open design questions — whether the temporary flag needs a new column, how cloud backup of the temporary folder is handled, and whether expiry should trash or hard-delete — are analyzed in [docs/alternatives.md](docs/alternatives.md) and [docs/security-and-privacy.md](docs/security-and-privacy.md).

## Repository structure

- [proposals/temporary-screenshot-storage.md](proposals/temporary-screenshot-storage.md) — the RFC: abstract, motivation, design, alternatives, testing, open questions
- [docs/problem-statement.md](docs/problem-statement.md) — who has this problem and why current workarounds fall short
- [docs/technical-design.md](docs/technical-design.md) — data model, expiration, cleanup, conversion, edge cases
- [docs/architecture.md](docs/architecture.md) — component responsibilities and data flow
- [docs/user-experience.md](docs/user-experience.md) — capture flow, settings, accessibility
- [docs/security-and-privacy.md](docs/security-and-privacy.md) — sensitive content, backup/sync, deletion honesty
- [docs/performance.md](docs/performance.md) — wakeups, idle maintenance, scale
- [docs/alternatives.md](docs/alternatives.md) — clipboard-only capture, app-level solutions, other designs considered
- [docs/open-questions.md](docs/open-questions.md) — unresolved decisions and the contribution path
- [research/aosp-code-analysis.md](research/aosp-code-analysis.md) — how screenshots work in AOSP today, with source links
- [research/existing-implementations.md](research/existing-implementations.md) — Mark, Pinshot, Shots, SnapFade, OEMs, ROMs, other OSes
- [research/issue-tracker-research.md](research/issue-tracker-research.md) — duplicate check and where a feature request belongs
- [assets/mockups/](assets/mockups/README.md) — conceptual UI mockups only (not real Android UI): `01-capture-preview.png`, `02-settings.png`, `03-temporary-collection.png`

## Status and next steps

1. ✅ Research: AOSP code, MediaStore machinery, existing implementations, duplicate check
2. ✅ This RFC and supporting documents
3. ✅ Publish this repository publicly under the author's GitHub account
4. ✅ File a feature request in the Google Issue Tracker (Framework component), linking this RFC, after a final logged-in duplicate search — filed as [issue 600392166](https://issuetracker.google.com/issues/600392166), status New at filing; filed is not accepted or endorsed
5. ⏳ Prototype only if there is maintainer interest, or as a standalone proof of concept in a fork

## License

[Apache License 2.0](LICENSE). This is a proposal document set, not affiliated with Google or the Android Open Source Project. "Android" is a trademark of Google LLC.
