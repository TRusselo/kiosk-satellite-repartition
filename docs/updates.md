# Updates on a device with one slot

This concerns `radar` and `lidar`, whose images install updates through BiscuitService and TWRP. **They must not be
repartitioned before this has changed.** Nothing below has been written yet.

## What happens today

1. BiscuitService downloads the release to its update folder: `/cache/biscuit-ota` on `radar`, `/data/biscuit-ota` on
   `lidar`.
2. TWRP installs it into slot A and starts it.
3. After a wait, BiscuitService restarts into TWRP and installs it into slot B.
4. Slot A becomes active again.

If writing slot A fails partway, TWRP makes slot B active, so the Echo still starts.

## What goes wrong with a stub for slot B

- Step 3 fails, so every update is reported as failed even though slot A has the new release.
- If writing slot A fails, there is nothing to switch to.

## What has to change

| Where | Change |
| --- | --- |
| `SystemUpdate.java` | Finish after `ok a` when `system_b` is too small to hold a system |
| `twrp-update.sh` | Refuse slot B on such a device. If slot A fails, try again and stay in TWRP rather than restart into a broken system |
| `radar`'s device settings | Set `ro.biscuit.ota.dir=/data/biscuit-ota`, as `lidar` does, because the new `cache` is 32 MB |

The files are in the
[LineageOS image's repository](https://github.com/TRusselo/lineageos-echo-plus-2-kiosk-satellite), under `common/dot/`
and `device/`.

## Partition numbers

The install zip checks that the system is partition 13 or 14 and the kernel 10 or 11. The planned layouts keep all the
numbers.

## The image must not be larger than its partition

An update covers the whole size the image was built for, not just the part in use. The `lidar` 2026.12.1 zip writes and
erases up to 1224 MB, the exact size of the partition. So a system partition can only shrink together with an image
built for the smaller size. That smaller image still fits devices with the original layout.
