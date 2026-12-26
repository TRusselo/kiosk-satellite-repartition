# Lenovo Smart Display 8 (`amber`, SD-8501F)

**User storage: 1077 MB to 2150 MB or 2077 MB, and a larger system partition.** The most useful of all.

| | |
| --- | --- |
| Status | A script exists and its tests pass. It has never written to a real display |
| Storage | 4 GB, 7405568 sectors |
| Runs | LineageOS 18.1 from slot B on one display, Lenovo's Android Things on the other |
| Recovery | None. It has fastboot |
| USB | Yes |

Here the system partition is too small as well: 492 of 502 MB are in use.

## Use the script

The display has its own guide and script in the `lineageos-lenovo-smart-display-kiosk-satellite` repository:
`docs/lenovo-smart-display-8-repartition.md` and `scripts/repartition-amber.py`. It writes the table, installs the system
again and erases user storage. Do not do this one by hand.

It needs an image built on 2026-12-25 or later. Older ones have a 500 MB product partition that no longer fits.

## Changes

| Partition | Now | New |
| --- | --- | --- |
| `system_b` | 512 MB | 768 MB |
| `vendor_b` | 128 MB | 128 MB |
| `oem_b` (holds `/product`) | 500 MB | 307 MB |
| `system_a`, `vendor_a`, `oem_a` | 1140 MB | 64 KB each |
| `userdata` | 1077 MB | 2150 MB or 2077 MB |

## Two layouts

Displays of this model come with one of two layouts:

| | User storage is | Now | Planned | New user storage |
| --- | --- | --- | --- | --- |
| 1 | In the middle, number 40 | [amber-1](../../tables/now/amber-1.csv) | [amber-1](../../tables/planned/amber-1.csv) | 2150 MB |
| 2 | Last, number 56 | [amber-2](../../tables/now/amber-2.csv) | [amber-2](../../tables/planned/amber-2.csv) | 2077 MB |

The script recognizes both and refuses any other.

## Good to know

- **Here slot B stays and slot A goes.** On the Echos it is the other way round.
- **The bootloader edits the table.** Each time the active slot changes, it swaps types and flags between the A and B
  partitions. A saved table is therefore out of date. Always start from the live one.
- The bootloader finds the system by partition ID.
- If the display cannot reach fastboot afterwards, it has to be repaired in Qualcomm's emergency mode (EDL).
