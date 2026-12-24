# Open Questions and Contribution Path

## Design questions needing owner input

1. **Temporary flag representation.** Explicit internal column (recommended) vs deriving state from `DATE_EXPIRES` on a published item? This is a MediaProvider-owner decision.
2. **Trash grace for expired temporary items.** Standard ~30 days, shortened (proposed 7), or configurable? Should there be an opt-in "delete immediately at expiry" setting?
3. **Duration set.** Is 1 hour the right minimum given idle-maintenance granularity? Should 30 days be the maximum? Custom durations?
4. **Settings placement and naming.** Settings → System → Screenshots is proposed, but AOSP has no screenshot settings screen today; owners may prefer Accessibility, Gestures, or Display. Naming: "Temporary screenshots" vs "Auto-delete screenshots"?
5. **Temporary collection path.** Standardize `Pictures/Temporary Screenshots`, or place it relative to each OEM's screenshot folder (some use `DCIM/Screenshots`)?
6. **Cloud backup defaults.** Should Google Photos / OEM galleries exclude the temporary folder from backup by default? AOSP cannot decide this for GMS apps, but the proposal's privacy value depends on it.
7. **Gallery conversion.** Should non-owner gallery apps be able to offer "Keep permanently" via existing write-request consent, or is conversion SystemUI/Settings/system-gallery only?
8. **Public API.** Stay internal and screenshot-scoped, or eventually expose expiring media to apps (API Council review, CTS)? This RFC recommends internal first.
9. **"Ask every time" default option.** Worth offering as a third mode for users who want a conscious choice per capture?
10. **Delete-after-sharing.** Add as a complementary setting (Samsung/Xiaomi prior art) in the same feature, or keep scope to timed expiry?
11. **Expiry reminders.** Optional notification before long-duration expiry, or strictly no notifications?
12. **Edited copies.** Any UX signal that editing a temporary screenshot creates a permanent copy, or documentation only?

## Contribution path (verified)

There is **no official AOSP RFC process** for external contributors proposing features without code. The official paths are:

1. **Feature request in Google Issue Tracker** — source.android.com explicitly invites feature requests there, asking for the problem and design considerations, and instructs filers to search open *and closed* issues for duplicates first, starring an existing issue instead of duplicating. The Framework component (192705) is the recommended target since screenshot capture lives in `frameworks/base`; Media (898361) is the alternative if the discussion centers on MediaStore. Source: <https://source.android.com/docs/setup/contribute/report-bugs>
2. **Gerrit patch** at android-review.googlesource.com, under the Individual CLA, reviewed by code owners who submit accepted changes themselves. Since 2025, Android development happens on an internal branch; external patches target the public release branch (`android-latest-release`) and accepted changes are cherry-picked internally. Sources: <https://source.android.com/docs/setup/contribute/submit-patches>
3. The `android-platform` Google Group is for technical discussion of AOSP internals and explicitly lists feature requests as off-topic, so it is not an RFC venue.

## Realistic expectations

Honestly assessed: most new Android platform features are developed internally by Google (and OEM partners through non-public channels). An external feature proposal touching SystemUI and MediaProvider faces low acceptance odds even with a working patch, and very low odds with an issue alone — rejection can be for product-direction reasons unrelated to quality, and feature requests commonly close as Won't Fix (Intended behavior / Infeasible).

The issue is still worth filing: it is the only official channel, it creates a public record others can star, and it provides the bug ID any future patch or feature flag would reference. A prototype patch is best treated as a portfolio-grade proof of concept unless maintainers signal interest first. An AOSP build environment (per official docs: ~400 GB free disk, 64 GB RAM, Linux) is a significant investment to make before that signal exists.

## Recommended sequence

1. Publish this repository for public discussion and correction.
2. Final logged-in duplicate search in Issue Tracker (open and closed).
3. File the feature request under Framework, linking this RFC, stating willingness to prototype.
4. Build the Phase 0 prototype only if there is maintainer engagement — or explicitly as a standalone proof of concept with no merge expectation.
5. If interest materializes: CLA, Gerrit patch against `android-latest-release`, feature flag agreed with reviewers, platform tests.

## Status of this proposal

Research and RFC: done. Repository publication and Issue Tracker submission: pending author approval. Nothing has been submitted to Google, and no maintainer has reviewed or endorsed this design.
