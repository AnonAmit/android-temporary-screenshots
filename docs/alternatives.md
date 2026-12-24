# Alternatives Considered

Each alternative is assessed against the goals in the [RFC](../proposals/temporary-screenshot-storage.md): lifetime chosen at capture, reliable automatic cleanup, zero friction by default, visibility, convertibility, accidental-loss protection, and reuse of platform machinery.

## 1. Clipboard-only capture (desktop model)

Windows Snipping Tool can copy to clipboard without saving; macOS offers copy-to-clipboard capture and a floating thumbnail you can delete before it saves; iOS offers Copy and Delete from the thumbnail. Android has no native equivalent.

- **Strengths:** nothing touches storage; perfect for paste-and-forget; proven UX on other platforms.
- **Weaknesses:** the screenshot is undiscoverable afterward — no gallery, no re-share, no edit-in-place, lost when the clipboard changes; many temporary screenshots *do* need to be found again within hours/days (payment proof, ticket, address). Clipboard contents have their own exposure (apps reading clipboard, clipboard history/sync).
- **Verdict:** complementary feature worth proposing separately; does not satisfy timed-storage goals. The two compose well: clipboard for minutes, temporary for hours-to-weeks, permanent for keepsakes.

## 2. Third-party auto-deleter apps (status quo)

Mark, Pinshot, Shots, and SnapFade implement timed deletion today (details in [existing implementations](../research/existing-implementations.md)).

- **Strengths:** available now; prove demand; iterate faster than the platform.
- **Weaknesses:** overlay/storage/notification/battery-exemption permissions; background-survival dependence; OEM folder heuristics; Play policy limits (SnapFade's all-files access keeps it off the Play Store); each app invents its own timers, bins, and failure modes; none can integrate with the system preview, settings, or trash semantics cleanly.
- **Verdict:** the existence of these apps is evidence *for* platform support, not a substitute for it.

## 3. SystemUI-private registry

SystemUI tracks temporary URIs and expiry in its own database and runs a `JobScheduler` cleanup that trashes/deletes as owner.

- **Strengths:** no MediaProvider schema or semantics change; fastest prototype; entirely within one component.
- **Weaknesses:** gallery apps cannot see expiry or temporary state; registry and MediaStore can diverge (moves, deletes, data clear, restore); cleanup depends on SystemUI scheduling rather than the media owner's maintenance; duplicates lifetime logic MediaProvider already has.
- **Verdict:** right for a Phase 0 UX prototype; wrong as the shipping architecture.

## 4. Derive temporary state from DATE_EXPIRES (no new column)

Temporary ≡ published + `DATE_EXPIRES` set. See [technical design](technical-design.md).

- **Strengths:** zero schema change; smallest MediaProvider diff.
- **Weaknesses:** implicit state machine; collides with any future published-item use of `DATE_EXPIRES`; maintenance must infer intent from column combination.
- **Verdict:** viable fallback if MediaProvider owners reject a schema change; explicit internal column preferred.

## 5. Hard delete at expiry (no trash)

- **Strengths:** shortest retention for sensitive content; simpler mental model of "gone."
- **Weaknesses:** irreversible on any mistake (wrong default, clock jump, forgotten keep); inconsistent with every other deletion path on Android.
- **Verdict:** rejected as default; possible opt-in setting, open question.

## 6. Ask on every capture

Modal or prominent Temporary/Permanent choice after each screenshot.

- **Strengths:** lifetime always consciously chosen; discoverable.
- **Weaknesses:** taxes every capture; reflexive dismissal; accidental choices under time pressure.
- **Verdict:** rejected. Configured default + one-tap override (this proposal) gets the benefit without the tax. An "ask" mode could exist as a third default option for users who want it — open question.

## 7. Auto-archive instead of delete

Google Photos already archives screenshots after 30 days (hides from main gallery).

- **Strengths:** exists; zero risk of loss.
- **Weaknesses:** file, storage cost, cloud copy, and privacy exposure all remain; fixed period; Photos-only.
- **Verdict:** solves clutter, not retention. Different problem.

## 8. Delete after sharing (OEM model)

Samsung/Xiaomi delete a screenshot shared from the capture toolbar.

- **Strengths:** matches one common flow exactly; shipped and understood.
- **Weaknesses:** covers only share-immediately; no keep-for-a-week; sharing later from gallery does not trigger it.
- **Verdict:** useful complement; could be added later as a setting alongside timed expiry, not instead of it.

## 9. General media expiration API

Let any app create expiring media via public API.

- **Strengths:** broader utility (expiring downloads, cache media).
- **Weaknesses:** public API surface, API Council review, CTS obligations, abuse surface (apps deleting user-visible media on timers), much larger design.
- **Verdict:** out of scope for this RFC. Screenshot-scoped, internal implementation first; generalize later only if owners want it.

## Summary

| Alternative | Capture-time choice | Reliable cleanup | Zero-friction default | Visibility | Verdict |
| --- | --- | --- | --- | --- | --- |
| Clipboard-only | Partial | N/A (no file) | Yes | No | Complement |
| Third-party apps | Yes | No | No | Partial | Status quo problem |
| SystemUI registry | Yes | Partial | Yes | No | Prototype only |
| Derived DATE_EXPIRES | Yes | Yes | Yes | Yes | Fallback |
| **This proposal** | **Yes** | **Yes** | **Yes** | **Yes** | **Recommended** |
