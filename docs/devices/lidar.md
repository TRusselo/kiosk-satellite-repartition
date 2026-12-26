# Echo Plus, 2nd gen (`lidar`)

**User storage: 4870 MB to 6093 MB.** There is little reason to do it: over 4 GB was free on every unit audited.

| | |
| --- | --- |
| Status | Planned. The table was edited and checked on a copy, and never written to a device |
| Storage | 8 GB, 15269888 sectors |
| Runs | LineageOS 18.1 |
| Recovery | TWRP in `swdl` |
| USB | None. It has to be wired to pads on the board |

## Changes

| Number | Partition | Now | New | New start | New sectors |
| --- | --- | --- | --- | --- | --- |
| 14 | `system_b` | 1224 MB | 64 KB stub | 2722816 | 128 |
| 15 | `cache` | 32 MB | 32 MB, moved | 2724864 | 65536 |
| 16 | `userdata` | 4870 MB | 6093 MB | 2790400 | to the end |

`system_a` stays where it is, so the system does not have to be installed again. It uses 529 of its 1224 MB. An image
built for 1024 MB would add another 200 MB to user storage.

## Before you repartition

1. [The updater](../updates.md) has to handle one slot. This is not done.
2. Slot A has to be active and running. One of the three units audited was running from slot B.

## Good to know

- The bootloader finds the system by partition ID. All three units have the same IDs. Keep them.
- **Never move or write `expdb` and `tee1`.** They hold the unlock. `swdl` holds TWRP.
- If it does not start, it can be repaired from the chip's boot mode, over wires. See
  [echo-plus-2-fastboot-twrp](https://github.com/TRusselo/echo-plus-2-fastboot-twrp).

Full tables: [now](../../tables/now/lidar.csv), [planned](../../tables/planned/lidar.csv).
