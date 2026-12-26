# Repartitioning Kiosk Satellite devices

These devices came with storage set aside for a second copy of the system, or with a system partition far larger than
it needs to be. This repository explains how to give that space to user storage, model by model.

It is mostly a guide. A single tool for every model is probably not worth building: see
[Why there is no tool](#why-there-is-no-tool).

> **Status, 2026-12-25:** the layouts are calculated and checked on copies of real partition tables. **None of them has
> been written to a device yet.** Each page says what is tested and what is not.

## Which device

| Device | Codename | User storage now | After | Worth it? | Blocked by |
| --- | --- | --- | --- | --- | --- |
| [Lenovo Smart Display 8](docs/devices/smart-display-8.md) | `amber` | 1077 MB | 2150 or 2077 MB | Yes, it doubles | First run on a real display |
| [Echo, 2nd gen](docs/devices/radar.md) | `radar` | 1272 MB | 2791 MB | Yes, it more than doubles | The updater |
| [Echo Plus, 2nd gen](docs/devices/lidar.md) | `lidar` | 4870 MB | 6093 MB | Little: over 4 GB is already free | The updater |
| [Echo Show 8, 1st gen](docs/devices/crown.md) | `crown` | 3948 MB | 5737 MB | Only if storage runs short | Needs its own smaller image |
| [Lenovo Smart Clock](docs/devices/smart-clock.md) | `mt8167s_som` | 5118 MB | 5617 MB | No: over 4 GB is already free | Choosing its system first |

## Read in this order

1. [How the storage is laid out](docs/background.md): slots, partition tables, and why user storage cannot simply grow.
2. The page for your device, above.
3. [Edit a partition table by hand](docs/edit-table.md): done on your computer, on a copy. Tested.
4. [Write the table to the device](docs/write-table.md): what has to happen, in which order. **Not tested.**
5. [Updates on a device with one slot](docs/updates.md): what must change on `radar` and `lidar` first.

Also here:

- [The audit](docs/audit.md) of nine devices that this is based on.
- `tables/now/`: the partitions each device has. `tables/planned/`: the ones it would get.

## Rules for every device

- **Work from the device's own table.** Never copy a table from another unit, even of the same model. Storage sizes and
  partition IDs differ, and on the Smart Display the bootloader keeps changing the table.
- **Change only where partitions start and how long they are.** Keep every name, ID, type, flag and number.
- **Shrink an unused partition, do not delete it.** The bootloader and the updater look for it.
- **Leave the bootloader, the keys and the calibration data where they are**, unless the device's page says otherwise.
- **Do not cut the power while a table is being written.**

## Why there is no tool

Editing the table is the same everywhere, and `sfdisk` already does it. The rest differs on each model:

| | `amber` | `radar` | `lidar` | `crown` | `mt8167s_som` |
| --- | --- | --- | --- | --- | --- |
| Written from | Running system | TWRP | TWRP | TWRP | Running system |
| System moves | Yes, reinstalled | No | No | Shrinks, new image | No |
| Other data moves | No | No | No | `persist`, `metadata` | No |
| Updater must change | No | Yes | Yes | Yes | Unknown |
| Repair over | USB (EDL) | Wires on the board | Wires on the board | USB | Not researched |

A script per model makes sense where there are several units and the change is worth it. `amber` has one already. If
`radar` works, `lidar` could share its script.
