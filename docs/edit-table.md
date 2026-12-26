# Edit a partition table by hand

This works on a copy, on a Linux computer. Nothing here changes the device.

**Tested** on 2026-12-25 with util-linux 2.42.4, on copies of the tables of `lidar`, `radar`, `crown`, `mt8167s_som` and both
`amber` layouts. Each time only the intended entries moved, every name, ID, type, flag and number stayed the same, no
partitions overlapped, and both copies matched.

You need root adb and `sfdisk`. On these LineageOS images, `adb root` works once **Rooted debugging** is on in the
developer options. Run `adb unroot` when you have the copies. With several devices connected, add `-s <device>` after
each `adb`.

## 1. Copy both tables

```sh
SIZE=$(adb shell cat /sys/class/block/mmcblk0/size | tr -d '\r')
adb exec-out "dd if=/dev/block/mmcblk0 bs=512 count=34 2>/dev/null" > head.bin
adb exec-out "dd if=/dev/block/mmcblk0 bs=512 skip=$((SIZE-33)) count=33 2>/dev/null" > tail.bin
stat -c '%n %s' head.bin tail.bin
```

It must print `head.bin 17408` and `tail.bin 16896`.

On the Smart Clock, which is rooted with Magisk, wrap the command:
`adb exec-out "su -c 'dd if=... 2>/dev/null'"`.

## 2. Make an empty disk of the same size

The file takes almost no space.

```sh
truncate -s $((SIZE*512)) disk.img
dd if=head.bin of=disk.img bs=512 conv=notrunc
dd if=tail.bin of=disk.img bs=512 seek=$((SIZE-33)) conv=notrunc
sfdisk --verify disk.img
```

Stop if it reports a damaged table. A note that the PMBR size does not match is normal on the Smart Clock.

## 3. Write down the table and edit it

```sh
sfdisk --dump disk.img > old.txt
cp old.txt new.txt
```

In `new.txt`, change only `start=` and `size=`, using the device's page and `tables/planned/`. For user storage, take
the last sector from the device's own `last-lba:` line:

```text
size = last-lba - start + 1
```

First check that your `old.txt` matches the file in `tables/now/`. If a start or size differs anywhere but at the end of
user storage, you have another layout. Do not use the planned one.

## 4. Apply it to the copy and check

```sh
sfdisk --no-reread --no-tell-kernel --wipe never --wipe-partitions never disk.img < new.txt
sfdisk --verify disk.img
sfdisk --dump disk.img | diff old.txt -
```

`diff` must show only the lines you edited, and only `start=` and `size=` may differ in them.

## 5. Cut out the two new copies

```sh
dd if=disk.img of=new-first.bin bs=512 skip=1 count=33
dd if=disk.img of=new-second.bin bs=512 skip=$((SIZE-33)) count=33
```

`new-first.bin` leaves out sector 0 on purpose. `sfdisk` rewrites that sector, and there is no reason to change it on
the device.
