# module/: the driver as an Amix kernel module

`make KIT=<amix>/kernel/dlm/build/kit/k30` (or `k46`) builds `build/<line>/mod.d/z3660rtg`
from the static driver's source (`../overlay/usr/sys/amiga/driver/zz9000`) with
`-DZZ9K_MODULE -DZZ9K_TARGET_Z3660 -DZZ9K_MONSW`, and the kit's checker passes it. The
`Makefile` header lists the inputs (`KIT`, `MONSWMOD`, `LOCALIZE_OBJCOPY`). `z3660rtg.keys`
holds the module's keys; `Master` is generated from it. `VERSION` is the module's version,
which the packages carry. `zz9000.7` is the manual page of the device.

## Boards

One object serves every board the driver knows, found at run time:

| Board | Found by | `GETINFO` zorro/product |
|---|---|---|
| The Z3660's onboard RTG | its AutoConfig entry (`0x144b`/1), or its fixed base at `0x10000000` when the list holds a Z3660 but no entry gave its RTG (the emulated 68030: `0x144b`/2 and /3 only); no setting needed | 3 / 1 |
| An MNT ZZ9000, Zorro II | AutoConfig `0x6d6e`/3 | 2 / 3 |
| An MNT ZZ9000, Zorro III | AutoConfig `0x6d6e`/4; above 1 GB through kernel mappings | 3 / 4 |

Two boards are served at once: unit 0 (`/dev/zz9000`, minor 0) and unit 1 (`/dev/zz9001`,
minor 1), each with its information node (minors 128 and 129). The Z3660 is always unit 0;
a ZZ9000 card beside it is unit 1. `zz9k_probe z3660|zz9000 [0|1]` (`../overlay/.../zz9000/tools/zz9k_probe.c`,
zz9k_probe(1M)) tells display.d's card files which board is on which unit, from `GETINFO`
on the information nodes alone.

Each board's last close returns only that board to native: a ZZ9000 through its own
pass-through, the Z3660 through the machine's monitor-switch line (monsw). A board that holds
the kernel console stays on RTG. The switch line is one for the machine: the console's output
sets it to RTG whichever board the console is on, so with X on the Z3660 and the console on a
ZZ9000, `monswctl status` reads native when X exits and RTG again at the next console line.

## Parameters

| Name | Default | Meaning |
|---|---|---|
| `blit` | 1 | 1: use the card's blitter where the board's row has it (the Z3660). 2: the ZZ9000's blitter too, which is off by default because no real card has yet shown its fills and copies coherent with the CPU's framebuffer accesses; for an emulated ZZ9000, or to test a real one. 0: the CPU draws |
| `fixed` | 0 | the Z3660 RTG's fixed base `0x10000000`. 0 (auto): read when the AutoConfig list holds a Z3660 identity (manufacturer 0x144B, product 1, 2 or 3) and no entry gave its RTG, as with the emulated 68030 (products 2 and 3 only) or amiberry's RTG stand-in; the read is guarded by `bprobe`, and a board that does not answer as the RTG is reported on one line and not attached. With no Z3660 listed nothing is read and nothing printed. 1: the same, and a machine with no Z3660 listed is told the base was not probed. -1: never read it. A Z3660 owner needs no setting on either CPU |
| `kvfb` | 0 | MiB of a framebuffer above 1 GB mapped for the kernel. 0 = the line's default: on k46 the largest whole MiB, at most 8, that leaves the kernel 1 MiB of its arena free (below); on k30 2. A request from 1 up is mapped as asked and halves only when the kernel cannot map it |
| `maxarea` | 8192 | pixels per blitter band (0 = the default) |

`zz9k_bsync` is a kernel variable, not a parameter (`modadmin -p`/`-w zz9k_bsync`). At 2, the
default, the Z3660 rows write each changed blitter parameter register twice (X1, Y1, X2, Y2,
X3, Y3, ROW_PITCH, COLORMODE, RGB, SRC, DST; the FILLRECT, COPYRECT and PAN writes stay
single). On a real 68060 the firmware can now and then take a register's previous value, and
a band is then drawn in the wrong place; the second write closes that window. Any other value
writes once, as 1.1.2-6 did. The ZZ9000 rows always write once. The load line
`zz9000: blitter parameters written twice (bsync 2)` names the setting.

On the 68030 line a ZZ9000 Zorro III card's console needs `kvfb=3` for its 1920x800 mode;
with the default it takes 1280x720 and says so on the console.

On the 68040/68060 line the mapping comes from the kernel's virtual arena (`sptmap`, 8 MiB on
current kernels), which the kernel heap, the u-areas and other drivers share. A heap that finds
no room there refuses stream buffers or waits for them for good, with memory free: X requests
over 8 KiB come out corrupted, clients stall, a CDE session never comes up. So the default maps
the largest whole MiB, at most 8, after which a free run of 1 MiB (256 pages) is still left, and
never less than 1 MiB (it says so on the console when even that leaves less). On an emulated
128 MB A4000 with a Zorro III ZZ9000 that is 3 MiB: 1074 pages free before, 297 after the mapping,
284 with X up, where the 4 MiB of 1.1.2-3 left 34. X, a CDE session and 16 busy clients took up
to 85 pages of the reserve.
3 MiB holds the 1920x800 console, which scrolls by copying the screen (the CPU on a ZZ9000, slow
across Zorro III), as it did with 4 MiB; its pan ring would need 6 MiB. `read`, `write`, `FILL`
and the CPU fills and copies reach the mapped part only (`ENXIO` beyond). User `mmap`, and so X,
reach the whole framebuffer either way. `kvfb=1` keeps the most room; the console then takes
800x600 and says so. A Z3660 RTG above 1 GB (`autoconfig_rtg YES`, not an Amix preset) needs
4 MiB for its 1920x1080 console, which a 128 MB box does not leave with the reserve: `kvfb=4`
gives it back at the reserve's cost.

## Loading on the released kernels

The module imports only what the 1.1 kits export (its kabi tags are `k30.1.2` and
`k46.1.2`, as the 1.1 module's), so it loads on the released 1.1 kernels of both lines.

## The framebuffer's cache class (k46)

At load the module asks the core for the fast class of unit 0's framebuffer window
(`DDI_FB_REGISTER`, `fb_register`, k46.1.6; amix-dlm contract C3-6 section 5): non-cacheable
but not serialised, so CPU stores to the framebuffer drain through the 68060's store buffer.
The register page keeps the serialised class. The reference is weak: on a k46 kernel before
1.6 the call does nothing and the module loads as before (its kabi tag stays `k46.1.2`); on
k30 there is no such class and no reference. The core reports an install or a refusal on
one console line.

## Known issue: a ZZ9000 Zorro III card on the 68030 line

On a k30 kernel a program drawing into its mapping of a board above 1 GB (a ZZ9000 in a real
Zorro III slot) can be killed by a `User BUS ERROR` (`FAULT:1`, after a console line
`WARNING: Hardware Bus Error @ <address>, (<physical> physical)`). The kernel's fault handler
probes the physical address of a valid user page as if it were a kernel address, which is true
only inside the first gigabyte, so a bus error there that it would otherwise retry ends the
process. The driver's page frames are right (the warning shows the expected physical address).
Seen in emulation only, under sustained drawing; k46 is not affected. A ZZ9000 configured as
Zorro II, or drawing through `write(2)`, avoids it.
