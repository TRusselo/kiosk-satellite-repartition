# Echo, 2nd gen (`radar`)

**User storage: 1272 MB to 2791 MB.** The best candidate among the Echos.

| | |
| --- | --- |
| Status | Planned. The table was edited and checked on a copy, and never written to a device |
| Storage | 4 GB, 7651328 sectors |
| Runs | LineageOS 18.1, the `biscuit` (Echo Dot 2nd gen) image |
| Recovery | TWRP in `recovery` |
| USB | None. It has to be wired to pads on the board |

## Changes

| Number | Partition | Now | New | New start | New sectors |
| --- | --- | --- | --- | --- | --- |
| 14 | `system_b` | 768 MB | 64 KB stub | 1867776 | 128 |
| 15 | `cache` | 784 MB | 32 MB | 1869824 | 65536 |
| 16 | `userdata` | 1272 MB | 2791 MB | 1935360 | to the end |

`system_a` and everything before it stay where they are, so the system does not have to be installed again.

Keeping `cache` at 784 MB instead would give 2039 MB, without moving the update folder.

## Before you repartition

1. [The updater](../updates.md) has to handle one slot and keep its downloads in `/data`. Neither is done.
2. Slot A has to be active. This bootloader always starts slot A's kernel. The active slot only chooses the system.

## Good to know

- **It calls itself `biscuit`.** Check the hardware instead: `/proc/idme/device_type_id` was `A7WXQPH584YP` on the unit
  audited. An Echo Dot (2nd gen) has `A3S5BH2HU6VAYF`.
- **Repairing the table:** the `radar` unlock package has `gpt-fix.sh`, which writes a stock table over USB from the
  chip's boot mode. It writes the first copy only, and its user storage ends at sector 7634910, where the audited unit's
  ends at 7651294. It brings the original layout back, so user storage has to be formatted again.

Full tables: [now](../../tables/now/radar.csv), [planned](../../tables/planned/radar.csv).
