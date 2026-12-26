# Lenovo Smart Clock (`mt8167s_som`)

**User storage: 5118 MB to 5617 MB.** Not worth doing now: over 4 GB was free, and its system may still change.

| | |
| --- | --- |
| Status | Planned. The table was edited and checked on a copy, and never written to a device |
| Storage | 8 GB, 15269888 sectors |
| Runs | Lenovo's Android Things 8.1 from slot A, rooted with Magisk |
| Recovery | None that can be reached. It has fastboot |

## Changes

| Number | Partition | Now | New | New start | New sectors |
| --- | --- | --- | --- | --- | --- |
| 28 | `oem_b` | 500 MB | 64 KB stub | 3763496 | 128 |
| 29 | `userdata` | 5118 MB | 5617 MB | 3765248 | to the end |

`oem_b` is right before user storage, so nothing else has to move.

The other slot B partitions (`system_b` 512 MB, `vendor_b` 64 MB, `boot_b` 32 MB) do not touch user storage. Using their
space means moving `oem_a`, which the running system needs. That was not planned in detail.

## Before you repartition

- **Decide which system it will run.** Slot B held a kernel and filesystems when audited, and was marked as able to
  start. The [LineageOS port](https://github.com/S7ruc7ureV01d/lenovo-smart-clock-lineage) runs from slot B.
- Find out what Android Things does about updates with no working slot B. This was not looked into.

## Good to know

- The bootloader finds partitions by ID and checks the system against its signature data (dm-verity). Never change the
  contents of `system_a`, `vendor_a` or `oem_a`.
- `proinfo`, `nvram`, `oem_bootloader_*`, `factory` and the bootloader partitions must stay as they are.

Full tables: [now](../../tables/now/mt8167s_som.csv), [planned](../../tables/planned/mt8167s_som.csv).
