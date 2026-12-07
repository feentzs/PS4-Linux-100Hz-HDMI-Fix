# PS4 Slim 100Hz HDMI Fix (AOC 22B35HM23 + MangoWM)

Quick notes on how I got native 1080p@100Hz working on the PS4 Slim (Baikal southbridge, `1002:9923`, Panasonic MN864729 HDMI bridge).

* **Tested on:** [Strawberry kernel 7.3.4 by rmux](https://gitlab.com/rmuxnet/linux)

## Why it didn't work out of the box

* The AOC 22B35HM23 advertises 100Hz as a PC timing (`DTD 2`, `vic = 0`), which the PS4's MN864729 HDMI chip rejects (it only outputs video for official CEA-861 VIC codes).
* The PS4 doesn't expose a direct I2C DDC bus, so standard `drm_edid_read()` ignores `drm.edid_firmware`.
* `amdgpu` initializes HDMI at ~2s during boot (before `/` mounts), so the custom EDID must live inside `initramfs.cpio.gz`.

## Step-by-Step Setup

### 1. Kernel Patch (`ps4_bridge.c` & `override.cfg`)

* Replaced `drivers/gpu/drm/amd/amdgpu/ps4_bridge.c` with the patched version (fixes register `0x7071` and switches to `drm_edid_read_custom()` so `drm.edid_firmware` works without DDC).
* Added to `configs/override.cfg`:
  ```text
  enable CONFIG_DRM_LOAD_EDID_FIRMWARE
  ```
* Built `bzImage` using `./build.sh --option 3 use=General lto=none` and replaced the old `bzImage` on the boot partition.

### 2. Generate Custom EDID with CEA VIC 64 (1080p@100Hz) & VIC 47 (720p@120Hz)

Stripped the `vic = 0` 100Hz DTD from the monitor's EDID, injected **CEA VIC 64** (and **VIC 47** as a fallback), and fixed the checksum:

```bash
sudo python3 -c '
import os
b = bytearray(open("/sys/class/drm/card0-HDMI-A-1/edid", "rb").read())[:256]
d = b[130]
dtd_start = 128 + d
if dtd_start + 18 <= 255 and b[dtd_start] != 0:
    b[dtd_start:255] = b[dtd_start + 18:255] + b"\x00" * 18
pos = 132
while pos < 128 + d:
    hdr = b[pos]
    tag, ln = (hdr >> 5) & 7, hdr & 0x1f
    if tag == 2:
        existing = list(b[pos + 1 : pos + 1 + ln])
        to_add = [v for v in (64, 47) if v not in existing]
        b[pos] = (tag << 5) | (ln + len(to_add))
        for i, v in enumerate(to_add):
            b.insert(pos + 1 + i, v)
        b[130] = d + len(to_add)
        del b[255 : 255 + len(to_add)]
        break
    pos += 1 + ln
b[255] = (-sum(b[128:255])) & 0xff
os.makedirs("/lib/firmware/edid", exist_ok=True)
open("/lib/firmware/edid/aoc100.bin", "wb").write(b)
'
```

### 3. Pack `aoc100.bin` into `initramfs.cpio.gz`

Must be done with `sudo` to preserve root permissions and `/dev` nodes:

```bash
cp /path/to/initramfs.cpio.gz /path/to/initramfs.cpio.gz.bak
sudo rm -rf /tmp/initrd_work && sudo mkdir -p /tmp/initrd_work
cd /tmp/initrd_work
zcat /path/to/initramfs.cpio.gz.bak | sudo cpio -idmv
sudo mkdir -p lib/firmware/edid
sudo cp /lib/firmware/edid/aoc100.bin lib/firmware/edid/aoc100.bin
sudo chown root:root lib/firmware/edid/aoc100.bin
sudo chmod 644 lib/firmware/edid/aoc100.bin
sudo sh -c "find . -print0 | cpio --null -ov --format=newc | gzip -9 > /path/to/initramfs.cpio.gz"
cd ~ && sudo rm -rf /tmp/initrd_work
```

### 4. Update `bootargs.txt`

Added to the single line in `bootargs.txt` (no line breaks):

```text
drm.edid_firmware=HDMI-A-1:edid/aoc100.bin
```

### 5. Auto-apply 100Hz in MangoWM

Added to `~/.config/mango/autostart.sh`:

```bash
wlr-randr --output HDMI-A-1 --mode 1920x1080@100 &
```