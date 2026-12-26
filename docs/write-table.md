# Write the table to the device

> **Not tested on any device.** This is the order the steps have to happen in, and why. Treat it as a plan to try on one
> unit you can repair, not as instructions to follow on every unit.

The Smart Display does not use this page. It has [its own script](devices/smart-display-8.md).

## Before

- [Edit the table](edit-table.md) and have `new-first.bin` and `new-second.bin` ready. Keep `head.bin` and `tail.bin`
  until the device has started.
- On `radar` and `lidar`, the image must already contain [the updater change](updates.md).
- On devices with slots, slot A must be active **and** running. In TWRP, `bcbtool get_active` prints the active slot.
- Know how you would repair this model if it does not start. Its page says how.

## Order

Do this from TWRP on the Echos. It runs from memory, so the system and user storage are not in use.

1. Unmount `/data` and `/cache`.
2. Move data that has to move (`crown` only), or [copy user storage](#keep-the-data).
3. If user storage is not being kept, clear the first 4 MB of its new place. Android formats it at the next start,
   because `/data` is marked `formattable` and its beginning is blank. On `radar` and `lidar`, do the same for the new
   `cache`.
4. Write the second copy of the table, then the first. If something goes wrong between the two, the first copy is still
   the old one.
5. Read both back and compare them. If either differs, write the old copies back before restarting.
6. Restart. The kernel keeps using the old table until then, so do not write to any partition in between.

The writes in steps 4 and 5, from the computer:

```sh
adb push new-first.bin new-second.bin /tmp/
SIZE=$(adb shell cat /sys/class/block/mmcblk0/size | tr -d '\r')
adb shell "dd if=/tmp/new-second.bin of=/dev/block/mmcblk0 bs=512 seek=$((SIZE-33)) && sync"
adb shell "dd if=/tmp/new-first.bin of=/dev/block/mmcblk0 bs=512 seek=1 && sync"
adb shell "echo 3 > /proc/sys/vm/drop_caches"
adb exec-out "dd if=/dev/block/mmcblk0 bs=512 skip=$((SIZE-33)) count=33 2>/dev/null" | cmp - new-second.bin
adb exec-out "dd if=/dev/block/mmcblk0 bs=512 skip=1 count=33 2>/dev/null" | cmp - new-first.bin
```

Use `adb push` and not `adb exec-in`, which has dropped the last block of a transfer on these devices. Both `cmp`
commands must print nothing.

## Keep the data

On `radar` and `lidar`, the space freed by slot B is larger than the data in use:

| Model | Free before the change | Data in use when audited |
| --- | --- | --- |
| `radar` | 735 MB | 391 MB |
| `lidar` | 1191 MB | 142 to 392 MB |

So user storage could move without leaving the device:

1. From TWRP, make a small ext4 filesystem where the new user storage will start. It must end before the old `cache`.
2. Copy everything in `/data` into it, with owners, permissions, SELinux labels and other extended attributes.
3. Write the new table and restart. Android mounts the small filesystem from the start of the larger partition.
4. Grow it with `resize2fs`, which these images include.

What was tested, on a computer: a filesystem of each of these sizes, holding a 300 MB file, grew to the full new size
with the file unchanged and no errors. What was not: the copy in TWRP, and growing it on a device while it is mounted.

## Without wires

The updater starts TWRP over Wi-Fi by leaving a script in `/cache/recovery/openrecoveryscript` and restarting into
recovery. A repartition script could be started the same way. It would have to do every check itself, since TWRP has no
adb over Wi-Fi. Until this has worked on a unit with wires attached, do not try it on one without.
