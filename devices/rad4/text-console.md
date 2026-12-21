# rad4: text console and the VGA question

Whether a RAD4 or RAD4-KM can show text in a firmware or loader context, what draws it, and whether a VGA-compatible path exists. Ratings are as defined in [README.md](README.md). Read for this page: the IP27 and IO6 PROMs 6.156, the IP35 PROM 6.210, PsiTech's IP27 PROM 5.30, the option ROM and the 1.3k kernel driver ([references/binaries.md](../../references/binaries.md)). The firmware detail is in [software/firmware](../../software/firmware/which-firmware.md); this page is the conclusion and what a loader has to do.

## Answer

| Question | Answer | Rating |
|---|---|---|
| Does a stock SGI PROM draw text on a RAD4 or RAD4-KM? | No. IO6 and IP27 6.156 and IP35 6.210 hold no `12d1` identity word with device `0104` or `0105` (the stock images have no RAD1 identity word or table row either; the only nearby `0101` is two separate immediates, `0x101` and `0x12d1`, a subsystem test. As a positive control the same scan does find the RAD4, RAD4-KM, `0100` and RAD1 rows in PsiTech's PROM), no board name and no install message. They list the card as an unknown PCI device | established |
| Does any PROM draw it? | Only PsiTech's IP27 PROM 5.30 (shipped in the 1.3k package), for Origin 200 and 2000 node boards. It copies the board's expansion ROM into node memory and sends every console character to that ROM's code. Output only | established, [psitech-ip27-prom.md](../../software/firmware/psitech-ip27-prom.md) |
| What draws the pixels? | The ROM code, which is MIPS64 code run by the host CPU (PCI code type `0x7f`), storing 32-bit pixels into the linear framebuffer with an 8 by 15 bitmap font. No drawing command reaches the board and no DMA is used. The board has no processor of its own that any shipped software names, so there is no on-card firmware | established (the drawing), inferred (no on-card processor) |
| Is there VGA text mode (`0xb8000`, `0x3c0` to `0x3df`)? | No path exists in any shipped software, and the card does not declare itself VGA-compatible. Text is rasterised by the host into pixels; the board has no character-cell hardware that any software uses | established (software, declared class), unknown (whether the silicon also decodes legacy VGA ranges) |
| Can a loader draw text on it without PsiTech's PROM? | Yes, but it has to bring the card up itself or run the board's ROM itself; see [What a loader needs](#what-a-loader-needs) | inferred |

## Identity of the RAD4-KM

| Fact | Value | Rating |
|---|---|---|
| PCI identity | `12d1:0105`. Under PsiTech's PROM the first configuration word reads `0x010512d1` | established |
| Class | `0x038000`: base class 3 (display controller), subclass `0x80` (other), programming interface 0. Both PCI data structures in the expansion ROM carry it (image 1 at ROM offset `0`, device `0104`; image 2 at `0x4600`, device `0105`), and so does the shipped RAD4-KM serial EEPROM image | established (parsed again for this page) |
| Difference from the RAD4 | the keyboard and mouse controller at BAR2 plus `0xe00000` ([km-controller.md](km-controller.md)); ROM image 2 (length `0x5e00`) carries the keyboard initialiser and key reader that image 1 (length `0x4600`) does not | established |
| ROM image 2 as held | the S-records stop at `0xa204`, short of image 2's declared end `0xa400`; the last 508 bytes are missing from the held file, so whether they are padding or code is not known (the text console draw and keyboard code read so far lie before `0xa204`) | established (the gap), unknown (the tail) |
| Subsystem IDs, revision of a real card | subsystem IDs inferred 0 (the PCI 9060 has no such registers, README Limits); revision unknown | inferred |

## What PsiTech's PROM recognises and initialises

The five identity words it matches, the install routine and the output path are in [psitech-ip27-prom.md](../../software/firmware/psitech-ip27-prom.md); the slot configuration and ROM copy are in [proms-and-kernel.md](../../software/rad4/proms-and-kernel.md). What matters here:

- It looks for the card only in its PCI scan of the Base-IO board's Bridge (eight slots) and sets up the first PsiTech board it finds; a later board gets no console. A card behind a separate PCI carrier is not reached by that scan (inferred from the scan's scope; the console install later walks the node's Bridge functions, which was not tied to a carrier) ([proms-and-kernel.md](../../software/rad4/proms-and-kernel.md#what-differs-from-the-stock-proms)).
- It sets only the memory-space and bus-master bits of the PCI command register (`|= 6`) and programs BAR0 (`0x10`), BAR2 (`0x18`) and the expansion ROM base (`0x30`). It never enables I/O space. That is read in the PROM's identity routine (payload `0x47040`: `ori` at `0x470a8`, `sw` at `0x470ac`); the other `|= 6` sites (`0x1ec68`, `0x4e45c`) and the `0xffff0006` mask at `0x49848` also never set bit 0 (established).
- It requires the ROM's first word to be `0xaa55`, picks the image whose PCI data structure identity matches the board and whose code type is `0x7f`, copies it to node memory (image offset 0 at `0x01800104`) and calls offset `0x74` (established).
- The PROM draws nothing itself. Everything on the screen comes from ROM commands 0 (initialise) and 1 (draw a character) ([rad4-option-rom.md](../../software/firmware/rad4-option-rom.md)).

## What the console writes (address map, BAR2-relative unless noted)

| Address | Write or use | Rating |
|---|---|---|
| BAR0 `+0x18` | `0xf84303c3` while the ROM runs, `0xf84003c0` on return (bus region descriptor) | established |
| BAR0 `+0x6c` | serial EEPROM bit-bang: chip select bit 25, clock bit 24, data out bit 26, data in bit 27; reads the 40-byte mode record, takes mode 0 when no EEPROM answers | established |
| BAR0 `+0x40` | mailbox, `0x424f4f21` once the console is up | established |
| BAR0 `+0x44`, `+0x48` (image 2) | keyboard and mouse codes: 0 no device answered, 1 a device that answered the reset with `0xaa` and then anything other than `0x00`, 2 one that answered `0xaa 0x00`. Channel A gives word 1, channel B word 2. Same detection as the driver's `init_duart` ([km-controller.md](km-controller.md#initialisation-init_duart-established)) | inferred (instruction stream of the routine at image-2 offset `0x960`, called from command 0 at `0x918`, read; its send and receive helpers were not read). Unverified. |
| `+0xf00000` | board control: cleared at start (bit 5 cleared and set again around the mode programming) | established |
| `+0x900000`, `+0x910000`, `+0x920000`, `+0x930000` | RAMDAC index low and high, single-cycle data, multi-cycle data: the RAMDAC initialiser, three identity gamma ramps, window tables | established |
| `+0xa00000`, `+0xa01000`, `+0xa03000`, `+0xb00000` | horizontal and vertical timing banks, loaded by the mode routine from the 40-byte mode record | established ([modes.md](modes.md)) |
| `+0xd00000` | pixel write mask, `0xffffffff` | established |
| `+0x000000` to `+0x7fffff` | framebuffer. Pixel `0x00RRGGBB` (blue in the low byte), row stride `width * 4`. Mode 0 is 1280 by 1024; the ROM first paints a gradient and two logo bitmaps over the whole frame, then clears the text area | established |
| `+0xe00000` (image 2) | keyboard and mouse controller, registers 64 KiB apart (`0x10000` status A, `0x30000` data A, `0x90000` status B, `0xb0000` data B for the key reader) | established for the key reader (read in full at image-2 offset `0x1538`) |

Text geometry in mode 0: cell 8 by 15 pixels, 80 columns by 34 rows, the area centred (origin pixel column 320, row 257 at 1280 by 1024), foreground `0xffffff`, background 0. The ROM interprets CR, LF, FF, BS and HT only: no escape sequences, no colours, no cursor addressing, and a scroll is a half-screen jump ([rad4-option-rom.md](../../software/firmware/rad4-option-rom.md#command-1-drawing-a-character)). A loader that sends ANSI escape sequences, as the ARC console convention expects of a firmware console, would see them drawn as literal characters (inferred: the ARC convention is from general knowledge of the NT loader, not checked against a held source).

Keyboard input, command 2, image 2 only: the PsiTech PROM never calls it. Read from the instruction stream (image-2 offset `0xf9c`): with no device selected it returns -1 at once; otherwise it polls the selected channel's receiver-ready bit and returns the byte. With a nonzero argument it counts rising edges of board-control bit 4 as a timebase and returns -1 when the count runs out; with a zero argument it waits for ever, because the loop has no exit except a key (**established**: the routine disassembled in full from `0xf9c` to `0x10b8`, 2026-12-21; it returns at once only when no key channel was selected). Which channel it reads is the last one that answered `0xaa` at start-up: A when only A answered, B when B answered (so with a keyboard on A and a mouse on B the ROM's key channel would be B). Unverified.

## No VGA path

| Evidence | Reading | Rating |
|---|---|---|
| Class `0x038000` in the ROM and the EEPROM image | the Linux class table names `0x0300` `PCI_CLASS_DISPLAY_VGA` and `0x0380` `PCI_CLASS_DISPLAY_OTHER` ([INDEX.md](../../references/documents/INDEX.md)); the card says "other" | established |
| ROM format | code type `0x7f`, bytes 2 to 3 of each image are zero, the body is big-endian MIPS64 position-independent code; not an x86 option ROM, so no BIOS could run it | established (decoded again for this page) |
| PROM and driver use | PsiTech's PROM enables memory and bus master only; the driver and ROM access only BAR0, BAR2 and the ROM window with aligned 32-bit memory accesses, and use no port or legacy address | established |
| Register map | the RAMDAC is addressed by four BAR2 ports; video timing comes from per-line words the host loads into timing banks ([modes.md](modes.md)); nothing resembles a VGA sequencer, CRTC, attribute controller or 8 KiB character plane | established (map), inferred (none exist) |
| SGI PROMs with a VGA path | only the IP35 (Origin 300) PROM 6.210. Its base I/O image brings up a card by running the card's x86 BIOS in an emulator (messages `xf86InitInt10 failed`, `BIOS init failed`, `VESA mode switch failed`), sets VESA mode `0x107` (1280 by 1024) or `0x105` (1024 by 768) (immediates at `0x13023b40` and `0x13023b4c` in the bring-up routine that starts at `0x13023ab4`), maps the linear framebuffer and the legacy I/O window and draws the textport there. The CPU image creates the VGA entry only for a function whose class word is exactly base 3, subclass 0, interface 0 on a board of one particular type. A RAD4-KM fails the class test, and its ROM could not run | inferred (the class test read in the decompiled discovery routine at payload `0x1fc47fe8`, the bring-up in the nested image at `0x13023ab4` to `0x13023dcc`; decompiler output is navigation, not read in full). Unverified. |
| IO6 and IP27 6.156 | the name `PCI VGA Graphics` and the word `vga` appear as device-type names only; the BIOS-emulation and VESA messages of the IP35 image are absent from both (the same string scan finds them in the IP35 image) | established |
| Legacy decode in the silicon | nothing shipped touches it, so nothing settles whether the board would answer `0xa0000` to `0xbffff` or the `0x3c0` ports | unknown |

IP35 is not a PsiTech host: the owner's guide lists O2, Octane, Origin 200 and Origin 2000 only, and PsiTech's kernel objects are built for IP27, IP30 and IP32.

## What a loader needs

Two situations, depending on the firmware:

1. **PsiTech's PROM 5.30 (Origin 200 or 2000, `console=g`).** The firmware has already assigned the BARs, run ROM command 0 and drawn the banner. A loader that goes through the PROM's console output gets 8 by 15 text at 80 by 34 with the controls above and nothing else. A loader that wants cursor addressing, colours or the whole 1280 by 1024 area draws glyphs itself: the framebuffer is BAR2 (read the programmed base from configuration word `0x18`), pixels are 32-bit `0x00RRGGBB`, and the mailbox (`BAR0 + 0x40` equal to `0x424f4f21`) says the ROM ran. The mode is whatever the EEPROM selected, and no shipped code reads it back out of the ROM; mode 0 (1280 by 1024) holds when there is no EEPROM answer. Input on the Origin 2000, which has no keyboard port of its own, has to come from the RAD4-KM controller, because the PROM's console input stays on serial.
2. **Any stock SGI PROM.** Nothing draws, and the PROM may leave the card unconfigured; this was not read for the stock PROMs and is unknown. The loader must set command bits 1 and 2, size and place BAR0 (at least `0x70` bytes), BAR2 (16 MiB) and, to run the ROM, the expansion ROM base; then either run the ROM exactly as the PsiTech PROM does (copy the matching image, relocate the seven base pointers at image offsets `0x3c` to `0x73`, load `t9` with the entry, call offset `0x74` with command 0 and the three window addresses) or repeat its sequence in its own code: the mode programming of [modes.md](modes.md), the RAMDAC initialiser and gamma ramps ([rad4-option-rom.md](../../software/firmware/rad4-option-rom.md#command-0-initialisation)), board control and write mask, then glyph stores. The driver's attach does the same when the mailbox is zero ([kernel-driver.md](../../software/rad4/kernel-driver.md)).

Either way there is no VGA fall-back to lean on: a loader built for VGA text memory or `int 10h` finds nothing on this board.

## What stays unknown, and the smallest probe

- Real-card configuration space: BAR types and sizes beyond BAR0, BAR2 and the ROM, whether any BAR is I/O-mapped, and whether the card claims legacy VGA ranges. Unknown: no shipped software or published source depends on them. Subsystem IDs are inferred 0 from the PCI 9060 data sheet (README, Limits); the smallest probe for all of these is one configuration-space read of offsets `0x00` to `0x3c`, which needs a card. A BAR size probe writes the registers and is not read-only.
- What the stock PROMs do to an unknown card's BARs. The held IO6 PROM image builds a node for every Bridge function ([the PCI table](../../software/firmware/sgi-prom-rad1.md#the-pci-table)); reading its BAR sizing and placement code would settle it. Nothing else on this page depends on it.
- The mailbox words 1 and 2 and the key channel on a real card with devices attached.

The smallest read-only probe, run from a loader on a machine that has a RAD4-KM and PsiTech's PROM: dump configuration dwords `0x00` to `0x3c` of the `12d1:0105` function, then read `BAR0 + 0x40`, `+0x44`, `+0x48` and the 120 pixel words of the first text cell (`BAR2 + (257 * 1280 + 320) * 4` for 15 rows of 8 at stride `0x1400`), with no writes. One run settles the declared class and BAR types, which BARs exist, the mailbox state, the pixel format and the origin. It does not settle legacy decode, which needs a guest access at a legacy address through a host bridge window, and none of the held SGI systems carries a RAD4. Until a board turns up, an emulator author chooses these values and documents the choice.
