# Quadcom-Pi-Computer
Quadcom Pi Computer is a custom computing system combining a Raspberry Pi 6 host CPU with a Qualcomm Snapdragon phone acting as an external Adreno GPU. The architecture features a 64-bit standard configuration (up to 64 GB CPU / 48 GB GPU software allocation caps) and a 128-bit **Pro model**. I am still testing the build on a custom board I'm building.

# pigpu: Raspberry Pi 6 drives a Snapdragon GPU, with security and module chips

    Pi 6 (your program, pigpu.hpp) --adb over USB--> phone: pigpu-server --> Adreno
      |-- USB serial --> Pico "PGTPM1"   security chip
      |-- USB serial --> Pico "PGMOD36"  64-bit module chip (optional: 128 bit)

## Supported hardware: this custom system only
> **Warning: pigpu does not work on a phone by itself.** Its architecture is different from a
> normal phone's. A normal phone runs apps and drives its own GPU. Here your program runs on the
> Raspberry Pi 6, and the phone only does GPU work sent to it over USB.

pigpu supports one setup: a Raspberry Pi 6 running your program, a Snapdragon phone acting as
its GPU, and the add-on chips shown above.

**You cannot use it on a Raspberry Pi Pico or any other device. It does not support mobile
either.** There is no phone app, and it cannot run on a phone or tablet by itself.

## Specifications

Figures are manufacturer or theoretical peaks unless marked as a limit in this code.
None has been measured on real hardware.

### Computer

| | Raspberry Pi 6 (CPU), not yet released | Raspberry Pi 6 Pro (CPU), conceptual | Snapdragon 8 Elite Gen 5 phone (GPU) |
|---|---|---|---|
| Processor | 8x Cortex-A76, 3.2 GHz, 64-bit | 16x Cortex-A76, 3.2 GHz, 128-bit Pro architecture | Adreno 840 |
| RAM | Up to 64 GB system cap (16 to 64 GB LPDDR4X base hardware) | Up to 64 GB system cap | 16GB up to 48GB LPDDR5X (16 and 24 and 32 and 48 GB options\*), set by phone, shared with its CPU |
| Memory bus width | 64-bit | 128-bit (Pro model) | 64-bit |
| Transfer rate per pin | 4,267 MT/s | 8,533 MT/s | 10,600 MT/s |
| Peak memory bandwidth | about 34.1 GB/s (273 Gbit/s) | ~136.5 GB/s (1,092 Gbit/s) | about 84.8 GB/s (678 Gbit/s) |

The chip maximum is shown for the phone; a particular phone may be slower or have less RAM.

**GPU Memory versions:**

| Memory Version | 16 GB | 24 GB | 32 GB\* | 48 GB\* |
|---|---|---|---|---|
| Chip | 8 Elite Gen 5 | 8 Elite Gen 5 | 8 Elite Gen 5 | 8 Elite Gen 5 |
| Memory Bus | 64-bit | 64-bit | 64-bit | 64-bit |
| Peak Memory Bandwidth | 76.8 GB/s | 84.8 GB/s | 99.3 GB/s | 113.8 GB/s |
| Bit Rate | 614 Gbit/s | 678 Gbit/s | 794 Gbit/s | 910 Gbit/s |

\* Hypothetical: the Snapdragon 8 Elite Gen 5 physically supports up to 24 GB and 84.8 GB/s peak bandwidth; 32 GB and 48 GB represent theoretical board configurations and the software allocation ceiling in `pigpu`.

The GPU gets less than the total, since Android uses part of it.

**Bit rate at 64-bit bus width:** the phone GPU's memory moves 64 bits per transfer at 10,600 MT/s,
a peak of 678.4 Gbit/s (84.8 GB/s).

### Links

| Link | Bit rate (signalling peak) | Carries |
|---|---|---|
| Pi 6 to phone, USB 3.0 | 5 Gbit/s, if phone and cable support it | commands and frames |
| Pi 6 to phone, USB 2.0 | 480 Mbit/s | same, more slowly |
| Pi 6 to each Pico, USB | 12 Mbit/s | Base64 text lines |

### Video data rate
The base is **2K (2560 x 1440)**, with HD and Full HD supported. The Adreno traces at the chosen size.
Frames are sent uncompressed, 32 bits per pixel.

| Setting | Frame | Size | At 30 frames/s | At 60 frames/s |
|---|---|---|---|---|
| `2k` (base) | 2560 x 1440 | 117.96 Mbit | 3.54 Gbit/s | 7.08 Gbit/s |
| `fullhd` | 1920 x 1080 | 66.36 Mbit | 1.99 Gbit/s | 3.98 Gbit/s |
| `hd` | 1280 x 720 | 29.49 Mbit | 885 Mbit/s | 1.77 Gbit/s |
| `native` | 640 x 360 | 7.37 Mbit | 221 Mbit/s | 442 Mbit/s |

USB 3.0 carries at most about 4 Gbit/s of data (5 Gbit/s signalling), usually less. So 2K at 60 frames/s
does not fit, 2K at 30 is close to the limit, and USB 2.0 cannot reach 30 frames/s even in HD.
These are data needs, not measured frame rates; GPU rendering time also counts.

### Video quality

| Setting | Render size |
|---|---|
| `auto` (default) | fits the screen, up to 2K |
| `2k` | 2560 x 1440 (maximum) |
| `fullhd` | 1920 x 1080 |
| `hd` | 1280 x 720 |
| `native` | 640 x 360, for slow links |

The picture stays 16:9, is centred with a black border, and is rendered smaller on a smaller screen.
To change the setting, edit `PIGPU_QUALITY` in `/etc/systemd/system/pigpu.service`, then run
`sudo systemctl daemon-reload` and `sudo systemctl restart pigpu`. Running by hand:
`PIGPU_QUALITY=hd ./shell`.

### Limits set in this code

| Item | Limit |
|---|---|
| GPU memory allocations | 48 GiB (the phone's physical RAM runs out first) |
| CPU memory cap | 64 GiB |
| GPU bus width | 320-bit maximum |
| CPU bus width | 64-bit target (standard Pi 6); 128-bit maximum (**Pro model**) |
| Data widths | 64-bit (widened to 128-bit in software via `wide.hpp`) |
| Bodies | 2,048 spheres |
| Frame size | 2560 x 1440 (2K) |
| Physics substeps per call | 16 |

## Files
- server.cpp, physics.comp, render.comp: phone (Vulkan)
- pigpu.hpp, chips.hpp: Pi 6 library
- chip.c, CMakeLists.txt: firmware for both Picos
- crypto.h (SHA-256, HMAC, Base64), protocol.h: shared
- shell.cpp, blit.hpp, quality.hpp, os/: boot screen, video quality settings and OS image stage
- buswidth.hpp, wide.hpp: bus checks and 64/128-bit layer
- demo.cpp, *test.cpp, run-local.sh: example and checks

## Status
Tested on one Linux machine with a software GPU and simulated chips. Not yet run on a Pi 6, Adreno
phone or Pico; the Android build, Pico firmware and OS image have not been built.

## Try on one Linux machine (simulated chips)
    sudo apt install g++ make python3 libvulkan-dev mesa-vulkan-drivers glslang-tools
    make check

## Real hardware (not yet tested)
1. On an x86-64 PC with the Android NDK: `make android NDK=/path/to/ndk`.
   This also creates your secret key (`key.h`, `key.bin`).
2. Same PC, with the Pico SDK:
   `cmake -B build-pico -DPICO_SDK_PATH=/path/to/pico-sdk && cmake --build build-pico`.
   Flash `tpm.uf2` to one Pico and `mod36.uf2` to the other.
3. On the Pi 6: `make demo test allowed.bin` (lists the programs allowed to use the GPU).
4. Push `pigpu-server-android`, `physics.spv`, `render.spv`, `key.bin` (from the PC) and
   `allowed.bin` (from the Pi 6) to `/data/local/tmp/` with `adb push`.
5. On the Pi 6:

       adb forward tcp:7777 tcp:7777
       adb shell /data/local/tmp/pigpu-server-android 7777 /data/local/tmp /data/local/tmp/key.bin /data/local/tmp/allowed.bin

6. In a second terminal: `./test && ./demo`. Rebuild `allowed.bin` after any code change.

## Anti-cheat: what it does and does not do
The server sends a one-time number. The Pi 6 hashes its own program, and the security chip
signs both. The server accepts commands only for a valid signature on a listed program.

It will not stop a determined cheater:
- The Pi 6 computes its own hash, so modified software can report the original one.
- The chip signs whatever the Pi 6 asks it to.
- A Pico is not a certified TPM; its key can be extracted with physical access.
- Whoever has adb access to the phone can read `key.bin` or replace the server.

For competitive play, keep the game state and checks on a server the player does not control.

## 64-bit module
Found automatically by asking each serial port for its ID. `read64` zero-extends
(upper 28 bits are 0); `read64_signed` copies bit 35 upward. Widening adds no precision
or memory. Lines on the chip links are Base64.

## 48 GB limit
`gpu.alloc(bytes)` throws `MemoryLimitError` when the server's total allocations would pass
48 GiB; exactly 48 GiB is within the limit. A phone runs out of physical memory long before
that, which raises a separate "out of physical memory" error.

## Other limits
Spheres only (up to 2048), frames up to 2560 x 1440, one client at a time.

## Custom OS image (`os/`)
Raspberry Pi builds its OS with [pi-gen](https://github.com/RPi-Distro/pi-gen): stage0 bootstraps
Debian and adds the kernel and firmware, stage1 makes it bootable, stage2 is OS Lite.
`stage-pigpu` goes on top: it compiles this code for Cortex-A76 (Raspberry Pi 6) and starts a ray-traced
home screen at boot. Kernel, bootloader and firmware are Raspberry Pi's, unchanged.

    git clone --branch arm64 https://github.com/RPi-Distro/pi-gen
    os/build-image.sh pi-gen          # image appears in pi-gen/deploy/

Before first use:
- Do steps 1, 2 and 4 above. For step 4, take `allowed.bin` from `/opt/pigpu/` on the
  booted image, since it lists the programs built into that image.
- Accept the phone's USB debugging prompt for the Pi 6 (run `sudo adb devices`).

The screen is traced on the Adreno at the chosen video quality, 2K by default. A 2K frame is about
14.7 MB over USB, so the cable limits the frame rate; `hd` is much lighter. To get the text console back:
`sudo systemctl disable --now pigpu` and reboot.

## Bus width limits (`buswidth.hpp`)
GPU at most 320-bit; CPU 64-bit target for the standard Raspberry Pi 6 and 128-bit maximum for the **Raspberry Pi 6 Pro model**. These are checks, not settings: width is fixed in hardware. Widths come from a small table of known chips; others print as unverified. Standard Pi 6 is 64-bit, Pi 6 Pro is 128-bit, and Snapdragon 8 Elite Gen 5 is 64-bit.

## 64/128-bit layer (`wide.hpp`)
Widens 64-bit values to 128-bit (unsigned or signed), adds with carry, and copies 16 bytes at a
time using NEON. The boot screen uses `copy128` to write the display. It runs on a 32, 64 or
128-bit memory bus alike; it does not make the bus wider or promise more speed.

