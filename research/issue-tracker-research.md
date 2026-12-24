# Issue Tracker Research and Duplicate Check

Research conducted December 2026.

## Duplicate check result

**No existing AOSP feature request for temporary/expiring/auto-delete screenshots was found** via public web search of issuetracker.google.com (queries included "temporary screenshot", "expiring screenshot", "auto-delete screenshot feature request"). Results were unrelated issues only.

Caveats, stated plainly:

- This was public web-search indexing, **not a logged-in search inside Google Issue Tracker**. A non-indexed, restricted, or differently-worded issue cannot be ruled out.
- Before filing, a logged-in duplicate search inside the tracker (open **and closed/fixed** issues, per official guidance) is required. If an equivalent request exists, the correct action is to star it and add a substantive comment linking this RFC — not to file a duplicate.

## Where a feature request belongs

Verified from official documentation (<https://source.android.com/docs/setup/contribute/report-bugs>):

- Feature requests go to the **Google Issue Tracker**, open to external public users. Filers should provide the problem solved and design considerations, search for duplicates first, and star existing issues instead of duplicating (stars inform priority).
- The platform component list has no dedicated SystemUI component. Relevant components: **Framework (192705)** and **Media (898361)**.
- Recommendation: file under **Framework (192705)**, since screenshot capture and preview live in `frameworks/base/packages/SystemUI`, and mention MediaStore/MediaProvider in the body. Triage may reassign to Media if owners prefer.
- Possible triage outcomes include Assigned/Accepted, or Won't Fix (Intended behavior) / Won't Fix (Infeasible) — for feature requests, Won't Fix means the request will not be implemented in Android.

## Other venues considered

- **android-platform Google Group:** for technical discussion of AOSP internals; explicitly lists bugs and feature requests as off-topic. Not an RFC venue. <https://groups.google.com/g/android-platform>
- **Gerrit (android-review.googlesource.com):** for code, under CLA, code-owner reviewed. Appropriate only after maintainer interest or as a proof of concept; see [open questions](../docs/open-questions.md) for build requirements and realistic odds.
- **No official AOSP RFC repository/process** for external feature proposals was found in the contribution documentation.

## Filing checklist (when approved by the author)

1. Logged-in duplicate search: temporary, expiring, auto-delete, ephemeral + screenshot, open and closed.
2. If duplicate found: star + comment with RFC link and any new technical detail. Stop; do not file.
3. If none: file feature request under Framework (192705) using the prepared draft, linking this repository.
4. Record the issue URL in this file and the README; update status honestly (filed ≠ accepted).

## Filing outcome (25 December 2026)

A logged-in duplicate search (open and closed issues) for temporary / expiring / auto-delete / ephemeral screenshot terms found no equivalent request; the closest hit, issue 339818330, covered only delete-after-sharing and is closed as obsolete. The feature request was therefore filed under Android Public Tracker > Framework as [issue 600392166](https://issuetracker.google.com/issues/600392166), status New at filing. The filing form offered no feature-request type, so the issue metadata type shows Bug; the title states it is a feature request. Filed is not accepted, reviewed, or endorsed.
