# rad4: behaviour a driver or model depends on

Reset state, interrupts, errors, ordering, byte order and the arithmetic the RAD4 needs. The RAD4 is a PLX PCI 9060 bus interface and an IBM RGB561 RAMDAC around board-local framebuffer and timing logic; facts about the two chips come from their published data sheets (**established for the chip**), and that they hold on this board rests on the driver using them that way (**inferred** unless the page says otherwise). Also known as: PsiTech RAD4 (`12d1:0104`), RAD4-KM (`12d1:0105`), RAD4C-KM (1999 product), `rad4pci`, `Xradsgi`, "RAD4 graphics head".

## Reset values

| Item | Reset state | Rating |
|---|---|---|
| PLX interrupt control and status (BAR0 0x68) | bits 8 (PCI interrupt enable) and 16 (local interrupt output enable) set, the rest clear | established for the chip (9060 data sheet Table 45) |
| DMA command and status (0x128: channel 0 in bits 7 to 0, channel 1 in bits 15 to 8) | Done bit (bit 4 of each channel) set | established for the chip (9060 data sheet Table 57) |
| PLX mailbox word 0 | zero with the shipped serial EEPROM image, which loads zero; a real card's value is unknown | software expectation for the image, unknown for a card |
| Board-local registers (BAR2 from 0xa00000: timing banks, board control 0xf00000, mask 0xd00000, RAMDAC state) | unknown | unknown |
| Cold, warm and PCI-function reset | unknown | unknown |

Unknown: the board-local reset values and the reset kinds; would be settled by a read-only dump of configuration space and the two board registers on a real card, which comes first because a read of those registers may have side effects (see [README.md](README.md#limits)); no published document or shipped software states them.

The two software start paths (driver sets the mode, or a firmware initialiser already did) are chosen by the mailbox and are not reset behaviour: see [modes.md](modes.md#configuration-eeprom-and-startup).

## Interrupts

Established for the chip (9060 data sheet Table 45); the driver's use is a software expectation: the control register at BAR0 0x68 holds the PCI interrupt enable (bit 8), doorbell and abort enables (bits 9 and 10), local-interrupt enable (bit 11), local interrupt active (bit 15, read-only), local interrupt output enable (bit 16), DMA channel 0 interrupt enable (bit 18) and DMA channel 0 interrupt active (bit 21, read-only). The driver ORs in 0x50900 (bits 8, 11, 16 and 18). The PCI line asserts while bits 15, 8 and 11 are set. The DMA interrupt reaches the host through the local output wired back to the local input (inferred, [README.md](README.md#bar0-bus-interface)); the board's frame event drives the same input. The handler's order and the frame-request protocol (board control bit 1 asks for an interrupt at the next frame, bit 5 is the status, bit 7 the keyboard controller enable) are in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md#interrupt-handler) and [README.md](README.md#board-control). The doorbell and abort causes are logged and masked by the driver; which status bit selects which is unresolved. Level or edge: PCI line semantics, level (inferred). The 9060's table marks only bits 2 to 0, 12 to 8, 19 to 16 and 27 of the control register writable (established for the chip). Bit 21 is named without an enable of its own, so that it reads set with bit 18 clear is inferred. DMADPR0 (0x110) reads back the next-pointer word of the last descriptor the channel loaded, as the chip reloads it from each descriptor (9060 data sheet section 3.6.2), and the driver rewrites it before every start. The 9060 routes a DMA interrupt only to its local interrupt output, gated by bits 16 and 18 (section 3.10.2, Table 45), and its suggested route to the host is that output wired to the local input (section 3.6.1); the board is taken to be wired that way from the driver's use, not from a schematic (inferred). Whether the board latches the frame status (bit 5 of board control) when no frame was requested, and gates only the interrupt, is unknown: the driver tests bit 5 only in its handler on a requested frame, and scans of the server and `rad4d` copies pulled from a running guest find no load of the control register's offset (0xf00000) as a constant, which shows only that neither appears to poll it, since an offset computed from a base escapes such a scan. A capture of the status register with bit 1 clear on a real board would settle it.

## Error behaviour

- DMA timeout: `size / 20 + 400000` microseconds, then abort (command 4) and polling Done up to 201 times; the driver logs "dma int timed out", reconnects the interrupt and wakes the waiter ([xserver-decode.md](xserver-decode.md#dma), [kernel-driver.md](../../software/rad4/kernel-driver.md#interrupt-handler)).
- A palette or window-ID load that never sees a frame is run by a 400 ms fallback timer, which logs "lut load no vblank timeout" or "wid load no vblank timeout".
- Doorbell and abort interrupts are logged and masked off. PCI parity or system error handling by the board is unknown; would be settled by the 9060 data sheet's error sections for LSERR# and SERR#, which the driver never enables.
- A mode index of 13 or more is refused by request 114 ([modes.md](modes.md#how-software-learns-and-changes-the-mode)); an out-of-range framebuffer access is a driver-side check, not hardware ([kernel-driver.md](../../software/rad4/kernel-driver.md#mapping-read-and-write)).
- A descriptor whose local address or byte count runs outside the 8 MiB of local memory: what the board does (a local bus error, a wrapped address or a dropped transfer) is unknown, because the 9060 data sheet leaves local-bus errors to the local logic and no board logic is documented; the driver only builds descriptors inside the 8 MiB. It would be settled by a chain with an out-of-range descriptor on a real card, or the board's local-bus logic description.
- EEPROM read: the data output must read zero after the last address bit or the read fails; EEPROM write polls with no timeout ([modes.md](modes.md#configuration-eeprom-and-startup)).

## Timing and ordering

- Plane mask first: the driver writes the mask register before each drawing operation and writes all ones only while it stores DMA descriptors; the previous mask is restored after the DMA wait returns ([xserver-decode.md](xserver-decode.md#dma)).
- Mode programming: board control bit 5 clear, PLL index 0x21 then M and N, timing banks, index 0x20, bit 5 set; no wait for PLL lock ([modes.md](modes.md#mode-programming-sequence)). The driver never writes the PLL, sync or timing banks with bit 5 set, so what the board does with such a write is unknown (the model refuses it as a guest error, which is the model's own rule); it would be settled by the board's logic description, or by writing a timing bank with bit 5 set on a card and reading the picture.
- Cursor: the cursor moves when the Y-high location register is written, so it is written last (RGB561 data sheet, [README.md](README.md#bar2-framebuffer-and-board-registers)).
- RAMDAC multi-cycle tables: two cycles for a window attribute or gamma entry, three for a colour or cursor entry; writing either index register restarts a partial entry ([README.md](README.md#ramdac-registers-the-software-uses)).
- DMA start: clear board-control bit 1 first, write the descriptor pointer, then mode 0x7c3, then command 3; the interrupt handler services only completion while a DMA runs ([xserver-decode.md](xserver-decode.md#dma)).
- A frame event is raised only while board-control bit 1 is set (inferred, [README.md](README.md#board-control)). The achieved DMA rate and the board's physical frame rate are unknown ([modes.md](modes.md#pixel-clock-arithmetic) gives the clock-derived rate, inferred); a timed transfer and a vertical-sync measurement on a real card would settle them.

## Revision differences

| Board | PCI identity | Difference |
|---|---|---|
| RAD4 | `12d1:0104` | the base board |
| RAD4-KM | `12d1:0105` | adds the keyboard and mouse controller at BAR2 plus 0xe00000 ([km-controller.md](km-controller.md)) and its interrupt enable (board control bit 7) |
| RAD4C-KM | not published | later product, October 1999; see below |

PLX part: the data sheet used is the 9060 (version 1.2); the 9054 Data Book adds a descriptor-fetch pointer bit and an endian register that the driver never uses ([xserver-decode.md](xserver-decode.md#dma)). Which part the board carries is unknown (a 9060-compatible interface is inferred from the driver). Release lineage and PCI revision values: unknown.

### RAD4C-KM

Established from PsiTech's RAD4-DS-1099 product sheet (1999), the only source: short universal 32-bit PCI card, 12 W; 8 MB VRAM, 64 MB/s framebuffer input bandwidth; programmable video clock to 200 MHz; programmable non-interlaced resolutions 2048 by 1024, 1600 by 1200, 1280 by 1024, 1024 by 768, 800 by 600 and 640 by 480, landscape or portrait; 3 by 8-bit pixels, 8-bit overlay; 3 by 256 by 10-bit gamma tables and a 3 by 10-bit DAC; outputs R, G, B, Hsync, Vsync with sync-on-green composite, combined HV or separate sync; HD-15 video connector and two 9-pin DIN PS/2-compatible keyboard and mouse connectors; hosts O2, Octane, Origin 200 and Origin 2000; IRIX 6.3, 6.4 and 6.5; the PsiTech Graphics Server (X11R6 and OpenGL) and a Merged Server for SGI's own X server; bundled keyboard and mouse sharing routine and a "set monitor" utility. Also from the sheet: EMI FCC Class A/B; operating environment 0 to 50 degrees C at 10 to 80 percent humidity and non-operating environment -40 to 60 degrees C at 10 to 95 percent, both non-condensing; box contents PCI card, user's manual, CD-ROM and software registration card, with no monitor, keyboard or mouse; configuration roles primary, secondary or combined multiple heads (an O2 or Octane takes one additional head per card, a second server for X and OpenGL; an Origin 200 or 2000 takes primary, secondary or multiple heads, the extra heads serving several screens or users); publication RAD4-DS-1099, copyright 1999 PsiTech, Inc. The sheet states no PCI identity, so `12d1:0105` must not be assumed. That its gamma and DAC figures match the RGB561 family is a capability match only, not a part identification (inferred). The name "RAD4C" is not explained by any held source. Reading it as a capacity variant plus the KM connectors is a guess, not established. A second mirrored file named `RAD4C-KM_Manual.pdf` is not a RAD4C-KM manual: it is an image scan whose OCR text is the 1997 RAD4 Owner's Guide, software revision 1.3, with no mention of RAD4C, so it is not an independent source for this board. Also unknown: whether the board uses the `rad4pci` driver family, a descendant or an unrelated driver; its framebuffer ASIC and RAMDAC identities; the controller silicon behind its two 9-pin DIN connectors; and which package revision gave it IRIX 6.5 support (the sheet lists 6.3 to 6.5). Registers, DMA, interrupts and reset of this board are unknown; nothing here transfers from the RAD4, and a driver or PROM for it, a photograph of the card or its configuration space would settle them.

## Byte order

Established for the chip: the 9060 has no byte-order control, PCI byte lane n is local lane n. Software expectation (driver): the driver's BAR accesses are 32-bit aligned loads and stores; descriptors are stored by the CPU with no reordering; flash accesses are byte-wide with the address XOR 3 on a lane-swapped bus. What reaches the card from an IRIX 6.5.30 host depends on the host bridge's per-slot swap bits, which are the host's contract. The buffered server's host-memory image holds each pixel as a big-endian 32-bit value (inferred). The board's own memory lane order is unknown and not visible to software. Details: [xserver-decode.md](xserver-decode.md#byte-order).

## Pixel formats and arithmetic

[README.md](README.md#framebuffer-pixel-and-plane-mask): 32-bit pixels, colour in bits 23 to 0 (red 23 to 16), overlay index in 27 to 24, window type in 31 to 28; plane-mask merge `new = (old & ~mask) | (value & mask)` (inferred). Gamma and bypass arithmetic ([README.md](README.md#colour-output-chain-and-gamma)): bypass output is c << 2 | c >> 6, the driver's start-up identity ramp is i << 2. Cursor: 64 by 64, two bits a pixel, leftmost pixel in bits 7 to 6 ([README.md](README.md#ramdac-registers-the-software-uses)).

## Algorithms

The pixel clock arithmetic is in [modes.md](modes.md#pixel-clock-arithmetic); the timing-word bit rules in [modes.md](modes.md#timing-words). The EEPROM protocol is the 93C46's: [modes.md](modes.md#configuration-eeprom-and-startup). No checksum or hash is computed by the board.

## Errata and driver workarounds

Quirks of the driver are recorded in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md#limits) and [../../software/rad4/driver-routines.md](../../software/rad4/driver-routines.md): the 400 ms fallback timers, the region-descriptor changes (BAR0 0x18: bit 22 cleared and bit 19 set around a DMA transfer, `0xf84003c0` during flash access, and `(old & 0xfaf7ffff) | 0x400300` in the interrupt handler when no DMA runs; the values are in [README.md](README.md#bar0-bus-interface)), the plane-mask guard around descriptor stores, and the overlay greyed-menu tiling quirk ([README.md](README.md#framebuffer-pixel-and-plane-mask)). No chip erratum is documented in the data sheets read; whether PsiTech worked around one is unknown, would be settled by the vendor's driver notes, which are not held.

## Board wiring

Software expectation from the driver, with the chip facts established by the data sheets: one PCI interrupt through the 9060's local input; the 9060 local bus is 32-bit (region descriptor 0xf84303c3); RAMDAC window ID is a separate 8-bit input (established for the chip), and the pixel word's top byte is taken to feed P31 to P24 (inferred: the chip's pins are established by the data sheet, but how the board wires pixel A to them is unknown, [README.md](README.md#the-top-byte-overlay-and-window-id)); the RAD4-KM keyboard and mouse controller is memory-mapped at BAR2 plus 0xe00000. Unknown: which pixel bits reach window-ID bits 3 to 0, how memory lanes reach the RAMDAC's pixel pins, the bit-to-plane order inside a mask group, the KM controller part and connector wiring, and the board's interrupt pin routing on each host; would be settled by a board photograph or schematic, none of which exists.
