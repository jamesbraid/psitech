# rad1: behaviour a driver or model depends on

Reset state, errors, ordering and the chip's own arithmetic for the RAD1. The RAD1 has no logic of its own beyond the graphics chip (a TI TVP4020 or 3Dlabs Permedia 2V, see [README.md](README.md#identity)), so chip facts come from the published TI/3Dlabs TVP4020 Hardware Reference Manual, Issue 6 (Library root `irix-artifacts`, `web.archive.org/vgamuseum.info/20241106143625/tvp4020_permedia_2_hardware_reference_manual_issue6.pdf`; the section numbers below are its own, so section 3.2.2 and 3.2.3 are PDF pages 34 to 36). The graphics-processor facts below come from the Issue 4 Programmer's Reference Manual (323 pages, Library root `irix-artifacts`, path `bitsavers.org/components/ti/TVP4020/local-copy/2156_TVP4020_PERMEDIA_2_Programmers_Reference_Manual_.pdf`, cited by its printed page numbers). A fact the manual states about the chip is **established for the chip**; that it holds on the board rests on the chip identity, which is **inferred**. Software-use facts are in [../../software/rad1/kernel-driver.md](../../software/rad1/kernel-driver.md). Also known as: PsiTech RAD1, RAD1 Graphics Head, `rad1pci`, Permedia 2 board.

## Reset values

Established for the chip (manual, Region 0 control registers, section 3.2):

| Register | Offset | Reset value |
|---|---|---|
| ResetStatus | 0x00 | 0; writing it starts a software reset of everything except the PCI interface; bit 31 reads 1 until the reset finishes |
| IntEnable | 0x08 | 0 (every interrupt source disabled) |
| IntFlags | 0x10 | 0 |
| InFIFOSpace | 0x18 | 0x20 (32 free words); the same manual calls the input FIFO 256 words deep, so the reset count and the depth disagree and which a fresh chip reads is unknown: a chip errata note on the FIFO depth, or the Permedia 2V hardware reference manual (not held), would settle it (the model's choice is its own). Both stock drivers wait for 100 free entries before the first initialisation, so the count must reach at least 100 on the board (inferred) |
| OutFIFOWords | 0x20 | 0; the output FIFO is 8 words deep (manual section 2.2) |
| VClkCtl | 0x40 | 0 (bits 0 and 1 select the pixel-clock PLL register set, bits 2 to 9 are the PCI clocks counted between RAMDAC accesses; section 3.2.9) |
| ErrorFlags | 0x38 | 0 |

The graphics-processor registers (Region Zero 0x8000 and up) have an undefined reset value in the manual; the driver clears the ones it uses, see [kernel-driver.md](../../software/rad1/kernel-driver.md#chip-initialisation). The software reset is distinct from a PCI reset, so a model needs both.

The video timing registers (ScreenBase, ScreenStride, HTotal, HgEnd and the rest of 0x3000 to 0x3080) and the palette address and data ports have undefined reset values in the manual; the pixel read mask (0x4010) resets to 0xff (sections 3.4 and 3.6). Because VClkCtl resets to 0, a chip nothing has initialised makes the kernel driver take its full-initialisation path at attach, and a chip the PROM console install has already programmed (it writes a clock source and a recovery time) makes it take the console-already-ran path; both paths go on to connect the interrupt and create the nodes (software expectation, `rad1pciattach` read in full). Unknown: the reset values of the Permedia 2V's own RAMDAC registers, which the held manual does not cover; would be settled by the Permedia 2V hardware reference manual, which is not held.

## Interrupts

Established for the chip (manual sections 3.2.2 and 3.2.3, Issue 6): `IntEnable` (0x08, read/write) and `IntFlags` (0x10) share one bit layout. Flags clear by writing a one to the bit; a zero leaves the flag alone; bit 31 of `IntFlags` mirrors the legacy VGA core's interrupt line, is read-only and is cleared in the VGA unit.

| Bit | Source |
|--:|---|
| 0 | DMA (output or input FIFO DMA done) |
| 1 | Sync (a sync tag reached the end of the pipeline) |
| 3 | Error (see below) |
| 4 | Vertical retrace |
| 5 | Scanline |
| 6 | Texture invalid |
| 7 | Bypass DMA |
| 8 to 12 | Video stream B, A, serial, DDC, external |
| 31 | VGA core (flags only) |

Software expectation (kernel handler): the stock driver enables bits 0, 1 and 7 (value 0x83), and its handler tests only those three; see [kernel-driver.md](../../software/rad1/kernel-driver.md#interrupts). The interrupt is a PCI interrupt on line A (software expectation, driver attach). It is level-sensitive: the PCI Local Bus Specification (Revision 2.2, section 2.2.6, interrupt pins) defines INTx# as level-sensitive, active low and open drain, and the chip's flags stay set until software writes a one to them, which is what a level source needs (established for the PCI bus from the published specification, which the Library does not hold; that the board adds no logic between chip and slot is inferred).

## Error behaviour

Established for the chip (manual section 3.2.8): `ErrorFlags` (0x38, write a one to clear) records a write to a full input FIFO (bit 0), a read from an empty output FIFO (bit 1), mixing FIFO-space and register-space accesses wrongly (bit 2, message error), a direct or register write to the input FIFO while its DMA runs (bit 3), video FIFO underflow (bit 4), and further bits for output-DMA, master, overwrite and video-stream errors. The error interrupt (bit 3 of `IntEnable`) reports them. The stock driver clears the error flags before each read-back chunk and never enables the error interrupt (software expectation, [kernel-driver.md](../../software/rad1/kernel-driver.md#dma)).

Driver-visible failures: a timed-out wait logs "write dma int timed out" and reconnects the interrupt; a failed flash byte returns error 14, a timeout 22; a failed resource map returns an I/O error ([kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash)). A write beyond the 8 MiB framebuffer window from the flat-file node fails with a fault.

## Timing and ordering

- Software must wait for input FIFO space before a batch of graphics-processor writes: the driver and the PROM textport poll `InFIFOSpace` against thresholds of 2, 3, 6, 9, 14, 20, 32, 40 and 100 words (the list in [registers.toml](registers.toml)), and the PROM waits for 100 entries before initialising (software expectation; the register is at 0x18, established by the manual, which settles the earlier inferred reading). The count is the number of free input FIFO entries: the chip takes one away for each register write the host makes and gives one back each time the graphics processor consumes an entry, and the value never exceeds the FIFO depth (Programmer's Reference Manual section 3.2.3, pages 10 and 11; established for the chip). A write made while the count is zero is lost and sets ErrorFlags bit 0 unless PCI disconnect is on (`DisconnectControl`, 0x68, which is not among the offsets the stock software uses, so it stays at its reset value; [registers.toml](registers.toml)). A busy primitive keeps the count low; an idle chip drains it back toward full within a few register writes (inferred).
- Output FIFO read-back (established for the chip, Programmer's Reference Manual section 3.2.5, pages 18 and 19; Hardware Reference Manual section 3.2.5): read `OutFIFOWords` (0x20) to learn how many entries wait, then read that many 32-bit words from the FIFO port at 0x2000. Every 32-bit address in the 4 KiB range 0x2000 to 0x2fff reads the same port, one word per read, in the order the chip produced them. Which categories reach the FIFO, and whether a tag precedes each data word, is set by `FilterMode` (0x8c00): with tag and data both enabled the tag comes first. A sync tag written to `Sync` (0x8c40) appears in the FIFO after all earlier work has finished, which is how the driver detects the end of a primitive without the interrupt. The driver only waits for `OutFIFOWords` to become nonzero and then drains the FIFO, so it does not depend on the word's value (software expectation); whether that word is the written tag or a tag word with data is unknown, and the `Sync` register entry of the same manual's register reference is the route to settle it. The FIFO holds 8 words, so the chip stalls a read-back until the host drains it; a read from an empty FIFO returns undefined data and sets ErrorFlags bit 1.
- The write to `Render` starts a primitive; `WaitForCompletion` or a sync tag with the sync interrupt marks the end (software expectation).
- The write to `ByDMAControl` starts a bypass transfer, so it must be the last of the six bypass registers written (see the next section).
- Both PLLs (memory and pixel) must report lock before use: the driver polls the lock bit up to 500 times after enabling the memory PLL (software expectation, [kernel-driver.md](../../software/rad1/kernel-driver.md#chip-initialisation)). Video refresh is off while the pixel clock and timing change ([modes.md](modes.md#the-three-modes)).
- Flash: the standard unlock sequence, then data polling up to 0x80000 reads ([kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash)). The driver never erases: it programs a 128-byte sector in place and then checks that all 128 bytes read back equal to what it wrote (established, `program_eeprom_sector` read in full). A classic NOR part can only clear bits on a program cycle, so a mode change that needs a bit set again (index 0 to 1, say) would fail that check; the stock software working at all therefore points to a part that erases a sector itself as part of the program (the AT29C512 family has 128-byte sectors and the same 0xaa, 0x55, 0xa0 prefix). A model should therefore replace the sector bytes rather than AND them; it follows that behaviour, read from the driver, and no named part (inferred). The part number is unknown; a flash dump or a board photograph would settle it.

## Graphics processor register facts

From the TI/3Dlabs TVP4020 (Permedia 2) Programmer's Reference Manual (PDF page numbers, 323 pages); established for the chip, software use as marked. Offsets are Region Zero.

- `RectangleOrigin` (0x80d0) and `RectangleSize` (0x80d8): X or width in bits 0 to 15, Y or height in bits 16 to 31 (page 241). In the origin, X and Y are each a 12-bit two's-complement value and the other bits of each half are ignored (Table 5.5, page 73; page 241).
- `FBHardwareWriteMask` (0x8ac0, page 209): a plain 32-bit AND mask on every framebuffer write, an SGRAM write-mask feature; for hardware write-masking the manual says to put the mask here and set `FBSoftwareWriteMask` (0x8820) to all ones (section 4.3.3, page 41).
- `FBReadMode` (0x8a80, page 211): bit 9 is read source enable and bit 10 read destination enable, general framebuffer-read-unit controls and not a "send to host" bit; reading bit 10 as the host-directed read-back selector is a model approximation, not the manual's text. The driver's own sequence is established: bit 10 set, a rectangle `Render`, then the output FIFO drained; that the chip also needs `FilterMode` to pass the colour data to the FIFO is inferred from the manual's `FilterMode` description above. The Permedia 2V hardware reference manual (not held) would settle how the colour reaches the FIFO.
- `WaitForCompletion` (0x8088, page 275): a write-only command that suspends the chip until all framebuffer writes have finished; it has no readable busy status.
- `TextureBaseAddress` (0x8580, page 260): bit 30 selects system memory against local buffer for the source.
- `Render` (0x8038): the primitive is in bits 7 to 6. A point or rectangle without the texture-enable bit draws a constant colour taken from `FBBlockColor` (0x8ac8) when the fast-fill bit is set, otherwise from `FBWriteData` (0x8830) when the logical-op mode's constant-write-data bit is set; with neither, the colour comes from the colour DDA unit. When `ColorDDAMode` (0x87e0) has its unit-enable bit set, bit 1 selects flat shading (0, the constant is `ConstantColor` at 0x87e8, packed alpha, blue, green, red, 8 bits each) or Gouraud shading (1, the colour starts at `RStart`, `GStart`, `BStart` and `AStart` and steps by the `dRdx` family along a span and `dRdyDom` family down the dominant edge, clamped to the 8-bit range, with alpha held at its start value) (established for the chip, Programmer's Reference Manual section 5.11, pages 105 to 108, and the Appendix A entry for `ColorDDAMode`). The stock driver uses Gouraud only for the red-to-green start-up gradient and leaves the unit disabled for every rectangle fill and copy ([kernel-driver.md](../../software/rad1/kernel-driver.md#chip-initialisation)). The trapezoid walks `StartXDom`/`D_X_Dom` (0x8000, 0x8008), `StartXSub`/`D_X_Sub` (0x8010, 0x8018) and `StartY`/`D_Y` (0x8020, 0x8028) as signed 16.16 fixed point and `Count` (0x8030) as a 12-bit scanline count (page 70, section 5.3.14; page 73, Table 5.5). The PROM's textport initialiser writes `D_Y` 0x10000 and `D_X_Dom` and `D_X_Sub` zero at mode set (IO6 PROM 6.156 standalone image, 0x11c16108 to 0x11c16110), which fits reading `StartY` and `D_Y` in 16.16 like the X axis (software expectation).
- A rectangle write is bounded by the framebuffer memory, not by the visible mode: rendering below the visible height (off-screen scratch, cursor storage) is routine on the chip. The stride is fixed by the mode's width, so only the X axis is bounded by the mode.
- Palette (0x4000 write address, 0x4008 data, 0x4018 read address): the public Linux `pm2fb` driver clears the palette by writing the write address once and then the data register three times (red, green, blue) per index for all 256 entries with no further address write, which only works if the chip advances the write index after each complete triple. The TVP4020's own RAMDAC does exactly that: after the blue write or read the address register increments, and past entry 255 it wraps to 0, with palette reads symmetrical, using the read address register (established for the chip, Hardware Reference Manual section 5.5, manual page 119). The Permedia 2V's RAMDAC has a different port layout and no manual here, so the same behaviour there rests on the shared driver pattern (inferred). The PROM textport path was seen writing 0x4008 1,536 times (software expectation, in a trace on an emulator model).
- The PROM's textport path (traced in an emulator run) writes `RasterizerMode` (0x80a0), 0x8c08, 0x8d80, 0x8f00 and 0x9300 once each, the bypass write mask at 0x1100, and the video timing range 0x3000 to 0x3078 including the screen base and stride; no read of any of them was seen and nothing here shows what the board does with them beyond storing them (software expectation).

Plane mask on the programmed-I/O and fill paths (software expectation, every store to 0x8820 and 0x8ac0 in `rad1pci.a` read): the driver writes `FBSoftwareWriteMask` (0x8820) once, all ones, in the chip initialiser, and never again. `FBHardwareWriteMask` (0x8ac0) takes all ones at initialisation. The programmed-I/O rectangle move, the patched fill and the patched copy then write the caller's own 32-bit mask word, taken from the first word of the request structure, to 0x8ac0, and every exit path writes it back to the board's saved mask, which holds 0x00ffffff from initialisation; the framebuffer clear in `fill_fb` writes all ones and then the saved mask. So the mask lives in the hardware register with the software mask left at all ones, as the manual recommends. The plane-mask request (120) does not touch either register; it writes the bypass write mask (0x1100) (`rad1pciioctl`, stores at the 0x1100 offset).

## Bypass DMA registers

Established for the chip (manual sections 3.2.19 to 3.2.25, pages 48 to 52); the driver writes the first six in this order and the write to the last starts the transfer.

| Register | Offset | Layout |
|---|---|---|
| ByDMAAddress | 0xa0 | PCI source address |
| ByDMAStride | 0xb8 | source line stride, bytes |
| ByDMAMemAddr | 0xc0 | destination in local memory, texel units, bits 0 to 23 |
| ByDMASize | 0xc8 | width bits 0 to 11, height bits 16 to 27 |
| ByDMAByteMask | 0xd0 | left-edge lane mask bits 0 to 3, right-edge lane mask bits 16 to 19, one bit per byte lane of the edge word |
| ByDMAControl | 0xd8 | mode bits 0 to 1, graphics-processor restart bit 2, data format bits 3 to 5, patch type bits 6 to 7, partial-product fields bits 8 to 16 |
| ByDMAComplete | 0xe8 | manual-trigger restart of the graphics processor, plus a read-only texture-invalid flag; the stock driver never touches it (software expectation) |

Software expectation: the driver always writes the byte mask 0x000f000f. What a closed lane does is the manual's reading (that byte of the edge word is left alone); no software exercises it. Completion raises `IntFlags` bit 7. The bypass DMA engine is separate from the DMA that feeds the graphics processor's input FIFO and writes local memory through the bypass, so a full input FIFO does not hold it back (established for the chip, Programmer's Reference Manual sections 3.5 and 3.6, page 22; Hardware Reference Manual section 2.7). The chip does not order a bypass transfer against primitives already queued in the FIFO; software that needs the two ordered must wait for a sync tag first (the manual's own rule, section 3.4), and whether the stock driver always does is not traced ([kernel-driver.md](../../software/rad1/kernel-driver.md#dma) is unverified for the transfer sequences). Unknown: at what point in the transfer the chip raises the completion flag (after the last word is written to memory, or when the last word is read from the host), and whether a graphics-processor restart (`RestartGP`) is held to the same point; neither manual states it, and the driver waits for the interrupt before using the data either way. The chip's completion-flag timing note in the Permedia 2V hardware reference manual (not held), or an errata note, would settle it.

## Byte order

The chip's Region Zero registers are not byte-swapped; the manual describes a second, byte-swapped alias of the graphics registers at 0x10000 to 0x17fff, which the stock software never uses (established for the chip; the software never using it is a software expectation from the driver reads, see [README.md](README.md#region-zero)). Every Region Zero access is an aligned 32-bit load or store. The flash is byte-wide. The driver's unlock addresses are the standard 0x5555 and 0x2aaa with the low two bits inverted (0x5556 and 0x2aa9), and it exclusive-ors the source byte index of every sector byte with 3 (established, `program_eeprom_sector` read in full). A flash part only recognises its own standard addresses, so the path from the CPU to the part must invert the low two address bits of a byte access, and the driver's index inversion then puts each byte of the settings structure at its natural flash address: the owner of the address inversion is the bus path between the CPU and the card, not the driver and not the card, and the model's bridge-side swap matches that (inferred; the path's own rule is the PCI bridge's, see the chips repository). Whether the bridge swaps framebuffer pixel words: the kernel driver asks for no swap, since the flags argument of each of its two window mappings and its two window translations (configuration space, registers, framebuffer, flash) is zero (established, `rad1drv.o` of IRIX 6.5.30, attach routine offsets 0x35c to 0x42c; the 6.5.4 build was compared by call lists only). With no request the bridge's swap bits stay as firmware left them and are clear at reset, and with them clear a 32-bit access keeps its 32-bit value ([the bridge byte-order page](https://github.com/jamesbraid/chips/blob/main/devices/bridge/byte-order.md), established from the Bridge specification's tables), so a 32-bit pixel store reaches the chip unchanged. That the Origin 200 slot behaves as that bridge description says, and that the PROM console leaves the bits clear, are inferred; a framebuffer read back through a real card would settle both.

## Revision differences

The stock software handles two chips (see [README.md](README.md#identity), [../../software/rad1/kernel-driver.md](../../software/rad1/kernel-driver.md)):

| Aspect | TVP4020 (`104c:3d07`) | Permedia 2V (`3d3d:0009`) |
|---|---|---|
| Memory boot address, timing word | 0x20, 0xe6002021 | 0x30, 0xe6012021 |
| Memory PLL | three memory-clock registers plus a status at index 0x33, lock bit 4 | indexed memory-clock control register |
| RAMDAC layout | the older port layout (`p2dac` space) | the newer one (`p2vdac`) |
| Palette requests 101 and 102 | ignored | honoured |
| PROM console | none (no table row) | supported |

A board's PCI revision is unknown (README). Which chip a shipped card carried is unknown; see [README.md](README.md#identity).

## Pixel formats and arithmetic

Software expectation, from the driver's tables and loader (modes.md, kernel-driver.md): the framebuffer is 32 bits per pixel (8888) in 8 MiB; the pixel clock is 14.31818 MHz times M over N times 2 to the P ([modes.md](modes.md#clock-arithmetic)); line stride uses the 33-row partial-product table ([modes.md](modes.md#memory-width-partial-products)); the cursor is 64 by 64 at two bits a pixel; the start-up gradient uses the colour DDA at 9.11 fixed point. Rasteriser coordinates and deltas are 16.16 two's complement words in which only a 12.15 field is significant: one sign bit, 11 integer bits and 15 fraction bits, with the integer part sign-extended and the unused low fraction bit zero; the trapezoid and line count is a 12-bit integer (established for the chip, Programmer's Reference Manual section 5.3.14 page 70 and the Appendix A entries for `StartXDom` and `dXDom`, page 203). The colour DDA increments and start values are 9.11 two's complement (1 sign, 8 integer, 11 fraction bits; Appendix A, `RStart` and its siblings). The hardware plane mask is `FBHardwareWriteMask` with the software write mask all ones (established for the chip, Programmer's Reference Manual section 4.3.3; the driver's all-ones software mask is a software expectation, see above). Bypass DMA 8-bit and 15-bit sources are staged and expanded through a texture copy ([kernel-driver.md](../../software/rad1/kernel-driver.md#dma)).

## Algorithms

The one computation is the PLL frequency formula and the mode-record arithmetic, in [modes.md](modes.md#clock-arithmetic). The flash programming algorithm is the generic two-cycle unlock sequence, described in [kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash). No hash, checksum or packet filter exists on this board.

## Errata and driver workarounds

Quirks of the stock driver, none of them chip errata: [kernel-driver.md](../../software/rad1/kernel-driver.md#known-quirks-of-the-stock-driver). No chip erratum is documented in the manuals read; whether PsiTech worked around one is unknown, would be settled by PsiTech's own driver and release notes, which are not held (open question on PsiTech's software).

## Board wiring

Software expectation (driver attach) for the interrupt line, established by the product sheet for the rest: the board takes one PCI interrupt (line A in the driver), a 64 KiB byte-wide flash behind the expansion-ROM or second window, an HD-15 connector and 8 MB SGRAM. No GPIO, strap or pin assignment is published. Unknown: the board's interrupt pin routing on the Origin 200 slot and any strap settings; would be settled by a board photograph or schematic, none of which exists.
