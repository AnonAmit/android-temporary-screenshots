# Problem Statement

## Screenshots have lifetimes; Android storage does not

People capture screenshots for reasons with wildly different time horizons. A boarding pass matters for a day. An OTP matters for a minute. A payment confirmation matters until the money lands. A photo of a whiteboard might matter for a semester. A screenshot of a chat might be kept for years.

Android treats all of these identically: a permanent file in `Pictures/Screenshots`, kept until the user manually deletes it. The user knows the intended lifetime at capture time — that is exactly when the information is available — but the platform gives them no way to express it.

## Who feels this

- **Anyone who screenshots transactional content:** OTPs, UPI/payment confirmations, tickets, addresses, Wi-Fi passwords, one-time codes. In markets where screenshot-sharing of payment confirmations is routine, this is daily behavior.
- **Users with small storage:** screenshots are individually small but accumulate into hundreds or thousands of files.
- **Privacy-conscious users:** sensitive screenshots linger, visible to every app with photo permission and included in folder backups, long after their purpose ends.
- **Everyone with a Screenshots album** they avoid opening because it is mostly noise.

## Why existing workarounds are not enough

| Workaround | Why it falls short |
| --- | --- |
| Manual deletion | Friction; postponed forever; bulk selection is error-prone |
| Third-party auto-deleter apps (Mark, Pinshot, Shots, SnapFade) | Need overlay, storage, notification, or battery-exemption permissions; depend on background survival; break under OEM background killing; folder-path heuristics differ per OEM |
| Samsung/Xiaomi "delete after sharing" | Only covers share-from-toolbar; no timer; no keep-for-a-week case |
| Google Photos auto-archive (30 days) | Hides, does not delete; fixed period; only inside Google Photos; file and cloud copy remain |
| Files by Google "old screenshots" cleanup | Manual confirmation; after-the-fact, not at capture |
| LineageOS delete chip | Manual, immediate; no lifetime concept |
| Clipboard-only capture (desktop model) | Not available natively on Android; loses discoverability, editing, and re-sharing |

Demand is demonstrated, not hypothetical: multiple maintained apps exist solely for timed screenshot deletion, OEMs ship partial versions, and tech press coverage of those apps explicitly notes the feature is still missing natively. See [existing implementations](../research/existing-implementations.md).

## The gap

What is missing is specifically **platform support**: a lifetime attached to the screenshot at capture, enforced by the component that already owns media expiry (MediaProvider), visible to galleries through existing metadata, with no extra permissions and no background app to keep alive. That is what the [RFC](../proposals/temporary-screenshot-storage.md) proposes.

## Success criteria

- A user can make "screenshots delete themselves after a day" true with one settings change, and override it per screenshot in one tap.
- Cleanup happens without any app running, survives reboot, and never deletes a permanent screenshot.
- A user who never enables the feature sees zero change.
- The platform never promises more than it delivers: approximate timing, trash grace, no secure-erasure claims, no cloud-deletion claims.
