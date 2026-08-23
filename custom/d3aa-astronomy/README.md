# Emisar D3AA astronomy firmware

This customization is for a single-channel Emisar D3AA using the D3AA
thefreeman driver, AVR32DD20 MCU, UPDI programming, and Anduril model `0161`.
It was made for astronomy use with SST-20 Deep Red emitters.

The completed double-click actions are changed to:

```text
OFF + 2C -> active ramp floor
ON  + 2C -> active ramp floor
```

The floor is whichever floor is configured for the active smooth, stepped, or
Simple UI ramp.  Normal ramping, configured ceiling, thermal regulation,
weak-battery protection, momentary turbo, AUX behavior, and hardware settings
remain upstream behavior.  OFF + 2C retains upstream click timing, so the first
click release can briefly show the memorized level before the completed 2C is
recognized and selects floor.

## Target verification

Both audited releases map model `0161` to `hank-emisar-d3aa` and detect the MCU
as `avr32dd20`.  This astronomy target uses the stock D3AA driver and firmware
configuration.  The emitter choice does not require a different target.

The relevant upstream handlers are:

- `ui/anduril/off-mode.c`: completed 2C from off.
- `ui/anduril/ramp-mode.c`: completed 2C while on.

Stock `OFF + 2C` requests `MAX_LEVEL`, which `nearest_level()` reduces to the
active ramp ceiling.  The D3AA default `ON + 2C` style requests full turbo in
Advanced UI and the ceiling in Simple UI.

There was no existing Anduril option for targeting floor.  The patch adds a
small generic `RAMP_2C_TARGET_LEVEL` hook, then enables it only in a thin custom
target which inherits `hank/emisar-d3aa/anduril.h`.  No ramp tables, current
calibration, thermal settings, AUX implementation, fuses, or hardware
definitions are duplicated or changed.

## Files and firmware images

The source target is `hw/hank/emisar-d3aa-astronomy/`.  Its model remains
`0161`, its architecture is `avr32dd20`, and its only behavior override is:

```c
#define RAMP_2C_TARGET_LEVEL  1
#include "hank/emisar-d3aa/anduril.h"
```

Prebuilt images are in `custom/d3aa-astronomy/firmware/`:

| Image | Purpose | MD5 |
| --- | --- | --- |
| `anduril.r2025-07-07.stock.hank-emisar-d3aa.hex` | Clean locally-built 2025 stock target | `2260f2976a880dc5d90f64d9016f5cf1` |
| `anduril.r2025-07-07.astro.hank-emisar-d3aa.hex` | 2025 release plus astronomy patch | `e936d4a8fdd3be04b5f002931842c6da` |
| `anduril.r2026-08-12.stock.hank-emisar-d3aa.hex` | Clean locally-built 2026 stock target | `54ef72237163f6c37efda6f45aee5f17` |
| `anduril.r2026-08-12.astro.hank-emisar-d3aa.hex` | Recommended current astronomy build | `864712610de6583645f997409ce98792` |

The 2025 builds use 11,489 bytes stock and 11,485 bytes astronomy.  The 2026
builds use 13,557 bytes stock and 13,555 bytes astronomy.  All use 210 bytes of
RAM for 2025 or 240 bytes for 2026.  The current full-tree regression completed
with 81 builds successful and zero failures.

The astronomy builds report model `0161` and include `#1` after the release
date to identify them as customized.  The generated Intel HEX address ranges
contain application flash only.  The ELF has upstream fuse declarations, but
Anduril's build command explicitly removes `.fuse` when generating HEX.

## Build the current custom target

Install the normal AVR toolchain, then run from the repository root:

```sh
sudo apt install gcc-avr avr-libc binutils-avr avrdude
./make hank-emisar-d3aa-astronomy
```

The generated file is:

```text
hex/anduril.hank-emisar-d3aa-astronomy.hex
```

Because a source customization makes the tree dirty, the version normally
reports as `0161.2026-08-12#1`.  If the customization is committed after the
release tag, Anduril may instead encode the number of commits since that tag.

## Apply the patch to a clean checkout

`d3aa-astronomy.patch` contains the reusable source change.  For example:

```sh
git switch --detach r2026-08-12
git switch -c d3aa-astronomy
git apply custom/d3aa-astronomy/d3aa-astronomy.patch
./make hank-emisar-d3aa-astronomy
```

The same patch also applies to `r2025-07-07`.  When applying it from another
checkout, copy the patch outside the repository first or refer to its full
path.

## Flash with AVRDUDE or AVRDUDESS

No hardware flashing was performed while creating these images.  Replace the
placeholders below with the Windows COM port and actual file path:

```powershell
avrdude.exe -c serialupdi -p avr32dd20 -P <COM_PORT> -U flash:w:"<PATH>\anduril.r2026-08-12.astro.hank-emisar-d3aa.hex":i
```

Do not add `-D` for this UPDI MCU.  AVRDUDE normally erases each affected flash
page before programming it; `-D` disables those page erases and can prevent
bits from changing from 0 back to 1.  Omitting `-D` does not request a chip
erase on an AVR8X/UPDI part.  Unaffected flash pages and EEPROM are retained,
and the command names no fuse or lock memory.  AVRDUDE verifies the written
flash by default.  Do not add the explicit chip-erase option `-e`.

The 2026 release substantially changed Anduril's AUX configuration and EEPROM
layout.  After upgrading from the 2025 firmware, perform a physical Anduril
factory reset immediately so old EEPROM bytes are not interpreted using the
new layout.

Restore only the saved factory firmware with:

```powershell
avrdude.exe -c serialupdi -p avr32dd20 -P <COM_PORT> -U flash:w:"<FACTORY_HEX>":i
```

For an exact restoration after the newer firmware has used EEPROM, restore
both saved dumps:

```powershell
avrdude.exe -c serialupdi -p avr32dd20 -P <COM_PORT> -U flash:w:"<FACTORY_HEX>":i -U eeprom:w:"<FACTORY_EEPROM>":i
```

Neither command contains a fuse or lock-memory operation.

## Put the customization on a personal fork

The source files do not depend on the Git remote; the include of
`hank/emisar-d3aa/anduril.h` refers to a local path in the checkout.  Keeping
ToyKeeper as `origin` is therefore not harmful, but a personal fork and branch
are the safer long-term place to commit, push, and rebase the customization.
It is not too late to do this with the current worktree:

```sh
git remote rename origin upstream
git remote add origin git@github.com:<YOUR_ACCOUNT>/anduril.git
git switch -c d3aa-astronomy
git add .gitignore custom/d3aa-astronomy hw/hank/emisar-d3aa-astronomy \
    ui/anduril/off-mode.c ui/anduril/ramp-mode.c
git commit -m "Add D3AA astronomy 2C-to-floor target"
git push -u origin d3aa-astronomy
```

For later upstream updates:

```sh
git fetch upstream
git rebase upstream/trunk
./make hank-emisar-d3aa-astronomy
```

Resolve conflicts by retaining the guarded `RAMP_2C_TARGET_LEVEL` branches and
letting the thin target continue to inherit the current upstream D3AA config.
