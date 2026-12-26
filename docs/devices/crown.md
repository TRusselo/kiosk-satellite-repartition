# Echo Show 8, 1st gen (`crown`)

**User storage: 3948 MB to 5737 MB.** Possible, but the most work of all the models.

| | |
| --- | --- |
| Status | Planned. The table was edited and checked on a copy, and never written to a device |
| Storage | 8 GB. The two units audited had 15273600 and 15269888 sectors |
| Runs | LineageOS 18.1 |
| Recovery | TWRP in `recovery` and `swdl` |
| USB | Yes |

**It has one slot, not two.** The unused space is in its system partition: 3103 MB, with 1027 MB in use.

## Changes

| Number | Partition | Now | New | New start | New sectors |
| --- | --- | --- | --- | --- | --- |
| 12 | `system` | 3103 MB | 1536 MB | 195584 | 3145728 |
| 13 | `cache` | 256 MB | 32 MB | 3341312 | 65536 |
| 14 | `persist` | 16 MB | 16 MB, moved | 3406848 | 32770 |
| 15 | `metadata` | 39.5 MB | 39.5 MB, moved | 3441664 | 80896 |
| 16 | `userdata` | 3948 MB | 5737 MB | 3523584 | to the end |

## Why it is hard

1. **The system image has to be smaller first.** The filesystem fills all 3103 MB today, so cutting the partition would
   break it. It needs an image built for 1536 MB, installed before the table changes.
2. **Ordinary updates would probably stop fitting.** The `lidar` update writes the full size its image was built for. If the
   `crown` one does too, a repartitioned Show can only use updates built for 1536 MB, from an update source of its own.
   This was not checked on a `crown` zip.
3. **`persist` and `metadata` are in the way.** They sit between the system and user storage, so their contents have to
   be copied to the new places first. The new places are inside the old system partition. What `persist` holds here was
   not examined. Treat it as data unique to the unit that cannot be made again.

## Good to know

- The partition is called `MISC` here, in capitals.
- The two units end at different sectors. Take the end of user storage from the unit's own table.
- The second unit's layout was read from the running system. Its raw table was not checked, because root adb was off.

Full tables: unit 1 [now](../../tables/now/crown-1.csv) and [planned](../../tables/planned/crown-1.csv), unit 2
[now](../../tables/now/crown-2.csv) and [planned](../../tables/planned/crown-2.csv).
