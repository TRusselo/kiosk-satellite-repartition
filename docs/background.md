# How the storage is laid out

## Two slots

Many devices keep two copies of the system, in slots A and B (`system_a` and `system_b`, `boot_a` and `boot_b`). An
update is written to the slot that is not running. If it does not start, the device can go back to the other one.

The cost is space. The second slot takes 1224 MB on the Echo Plus and about 1140 MB of the Smart Display's 3616 MB.

The Echo Show 8 (1st gen) has one slot. Its unused space is inside a 3103 MB system partition that holds about 1 GB.

### What you give up

With one slot there is no second system to go back to. If an install fails, the device has to be repaired from TWRP or
fastboot. On a device with a USB port that is a nuisance. The Echo (2nd gen) and the Echo Plus (2nd gen) have none:
repairing one that cannot reach TWRP by itself means attaching wires to its board.

## The partition table

The table (GPT) lists each partition's name, ID, type, flags, first sector and last sector. A sector is 512 bytes here.

| Sectors | Contents |
| --- | --- |
| 0 | Protective MBR |
| 1 | Header of the first copy |
| 2 to 33 | Entries of the first copy |
| ... | Partitions |
| last 33 | Second copy: 32 sectors of entries, then its header |

Both copies carry checksums. All the devices audited have 128 entries of 128 bytes.

A partition's **number** is its place in the list, not on the disk. Moving a partition does not renumber it.

## How the system is found

| Model | The system is found by |
| --- | --- |
| `amber`, `lidar`, `mt8167s_som` | Partition ID, from the kernel command line |
| `radar`, `crown` | Partition name |

The Echo unlocks (amonet-koboreru and kaeru) look up `expdb`, `misc` and the recovery partition by name. So moving
other partitions should not matter to them. That comes from reading their source and the devices' settings, not from
starting a device with a changed table.

## Why user storage cannot simply grow

User storage sits after the space that becomes free, so it has to grow at its **front**. An ext4 filesystem can only
grow at its end. That leaves two ways:

- **Erase it.** Everything is lost, including Wi-Fi settings. An Echo without a screen then has to be set up again over
  USB or its setup network.
- **Copy it.** See [Keep the data](write-table.md#keep-the-data).
