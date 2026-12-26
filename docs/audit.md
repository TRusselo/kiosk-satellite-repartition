# Partition audit, 2026-12-25

Nine devices, five models. Everything was read-only. Sizes are in MB (1024 x 1024 bytes).

## Results

| Model | Units | Two slots? | User storage now | Possible | Gain |
| --- | --- | --- | --- | --- | --- |
| Lenovo Smart Display 8 (`amber`) | 2 | Yes | 1077 | 2150 / about 2076 | about 1000 |
| Echo 2nd gen (`radar`) | 1 | Yes | 1272 | 2791 | 1519 |
| Echo Plus 2nd gen (`lidar`) | 3 | Yes | 4870 | 6094 | 1223 |
| Echo Show 8 1st gen (`crown`) | 2 | **No** | 3948 / 3946 | about 5735 | about 1790 |
| Lenovo Smart Clock (`mt8167s_som`) | 1 | Yes | 5118 | 5618 | 499 |

The possible sizes are calculated. None has been written to a device.

| Model | System partition | Used in it | User storage used |
| --- | --- | --- | --- |
| `amber` (LineageOS unit) | 512 | 492 | 149 |
| `radar` | 768 | 542 | 391 |
| `lidar` | 1224 | 529 | 142 to 392 |
| `crown` | 3103 | 1027 | 713 (one unit; 980 on the other) |
| `mt8167s_som` | 512 | 432 | 331 |

## How each device finds its partitions

| Model | System found by | Evidence |
| --- | --- | --- |
| `amber` | Partition GUID | Kernel command line |
| `lidar` | Partition GUID; the GUIDs are the same on all three units | Kernel command line, raw tables |
| `mt8167s_som` | Partition GUID, with dm-verity on system | Kernel command line |
| `radar`, `crown` | Partition name | fstab, mounts |

The Echo unlocks look up `expdb`, `misc` and the recovery partition by name (amonet-koboreru and kaeru source).
Nothing found so far depends on where `system_b`, `cache` or `userdata` sits. **No bootloader here has been shown to
start from a changed table yet.**

## What blocks each model

### lidar and radar

- The updater installs every release into slot A and then slot B (`SystemUpdate.java`, `twrp-update.sh`). Without a
  real slot B, every update ends as failed. The updater must learn about single-slot devices first.
- If writing slot A fails today, the updater switches to slot B. A single-slot device has no such switch. These
  models have no USB socket, so repairing one that does not start means wires on its board.
- The install zip checks partition numbers 10, 11, 13 and 14. Those numbers must not change.
- An update writes the full size of the system image: the `lidar` zip erases up to 1224 MB. `system_a` therefore has
  to keep its size until a smaller image is built. The figures above keep it.
- One `lidar` was running from slot B and has to move to slot A first.
- `radar`: 752 MB of the gain is `cache`, where the updater stores its download. That has to move to `/data`, as on
  `lidar`. Without that change user storage reaches 2039.
- `radar` runs the `biscuit` (Echo Dot 2nd gen) image and reports that name. Its hardware ID is not the Dot's, and its
  layout matches the table in the `radar` unlock. A tool must identify devices by hardware ID.

### crown

- One slot only. The unused space is the 3103 MB system partition, which holds about 1 GB.
- Needs a smaller system image. An update built for 3103 MB should not fit a smaller partition, so these units would
  also need their own builds and update source. Checked on the `lidar` zip only, not on a `crown` one.
- `persist` and `metadata` sit between the system and user storage, so their contents have to be moved.
- The two units have slightly different storage sizes. The end of user storage must be read from the device.

### mt8167s_som

- Runs Lenovo's Android Things from slot A. Slot B holds a second, bootable-looking system.
- `oem_b` touches user storage and gives 499 MB without moving anything. The 512 MB `system_b` does not touch it.
- Worth deciding after the operating system is chosen.

### amber

- The tool already exists in the Lenovo LineageOS repository (`scripts/repartition-amber.py`) and has not been run on
  a display. The two displays have different layouts.

## Proposed common method

1. Identify the device by hardware ID, and refuse anything whose table is not a known one.
2. Edit only the start and end of entries in the device's own live table. Keep names, GUIDs, types, attributes and
   entry numbers. Shrink unused slot B partitions to a stub instead of deleting them.
3. Read the storage size from the device.
4. Write the second copy of the table, then the first, and read both back.
5. Use a layout per model, and a separate way of running it per platform: TWRP for Echos, fastboot for `amber`.

User storage grows at its front, so it cannot simply be enlarged. It is either wiped or copied. On `lidar` and `radar`
the freed slot B area is larger than the data in use, so TWRP could copy user storage there, change the table, and let
Android grow it after the restart. That would keep settings and Wi-Fi. TWRP can be started over Wi-Fi by the same route
the updater uses. **This is an idea and is untested.**

## Limits of this audit

- `amber` unit 2: from a saved copy of its table. It did not accept adb.
- `crown` unit 2: root adb is switched off, so the raw table and its second copy were not checked.
- All other tables: both copies match and their checksums are correct.
