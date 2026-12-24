# Performance

The performance story is short because the design adds almost no work.

## What runs, and when

| Activity | Cost | Frequency |
| --- | --- | --- |
| Capture (permanent) | Unchanged, plus one settings read | Per screenshot |
| Capture (temporary) | Same insert/publish; sets expiry + flag instead of clearing expiry | Per screenshot |
| Mode chip tap | One MediaStore update + file move within same volume | Only on explicit tap |
| Expiry cleanup | One indexed query + row updates, inside existing idle maintenance | At idle, with existing pending/trash purge |
| Settings count | One aggregate MediaStore query | When Settings screen opens |

## No new wakeups

Cleanup deliberately does **not** use alarms, exact timers, periodic jobs, or a foreground service. MediaProvider idle maintenance already runs to purge expired pending and trashed items; temporary expiry adds a transition to that existing pass. The device is never woken to delete a screenshot. This is also why expiry timing is approximate — a conscious trade of precision for zero battery cost, acceptable for hour-to-month durations.

Contrast with app-level implementations, which need foreground services, exact alarms, battery-optimization exemptions, or periodic `WorkManager` work (minimum 15-minute period, inexact under Doze) — all to approximate what idle maintenance already does for free.

## Scale

- The maintenance query is bounded by `is_temporary = 1 AND DATE_EXPIRES < now`; with an index on the expiry/flag columns (MediaProvider already indexes expiry-related queries for trash purge), cost scales with the number of *expired* items, not total media.
- Even pathological collections (tens of thousands of temporary screenshots expiring at once after a month powered off) are handled as a batch row transition to trash; file deletion then follows the existing trash purge path, which already handles bulk expiry.
- The long-offline safeguard (extending rather than mass-purging items expired long ago) also bounds worst-case work after clock jumps.

## Storage overhead

- One additional column per MediaStore row (internal flag) and reuse of the existing `DATE_EXPIRES` column: negligible.
- No duplicate copies: conversion moves the file within the volume; thumbnails stay attached to the row.
- Net storage effect is negative (less retained data), which is the point.

## Capture latency

Mode selection reads a cached per-user setting; `ImageExporter` writes the same bytes to the same kind of location. No measurable capture-path regression is expected; the preview chip is one additional action in an existing actions list.
