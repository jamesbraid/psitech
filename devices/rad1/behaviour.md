# rad1: behaviour a driver or model depends on

Reset state, errors, ordering and the chip's own arithmetic for the RAD1. The RAD1 has no logic of its own beyond the graphics chip (a TI TVP4020 or 3Dlabs Permedia 2V, see [README.md](README.md#identity)), so chip facts come from the published TI/3Dlabs TVP4020 Hardware Reference Manual, Issue 6 (Library root `irix-artifacts`, `web.archive.org/vgamuseum.info/20241106143625/tvp4020_permedia_2_hardware_reference_manual_issue6.pdf`; the section numbers below are its own, so section 3.2.2 and 3.2.3 are PDF pages 34 to 36). The Issue 4 programmer's manual held in this repository was not used for this page. A fact the manual states about the chip is **established for the chip**; that it holds on the board rests on the chip identity, which is **inferred**. Software-use facts are in [../../software/rad1/kernel-driver.md](../../software/rad1/kernel-driver.md). Also known as: PsiTech RAD1, RAD1 Graphics Head, `rad1pci`, Permedia 2 board.

## Reset values

Established for the chip (manual, Region 0 control registers, section 3.2):

| Register | Offset | Reset value |
|---|---|---|
| ResetStatus | 0x00 | 0; writing it starts a software reset of everything except the PCI interface; bit 31 reads 1 until the reset finishes |
| IntEnable | 0x08 | 0 (every interrupt source disabled) |
| IntFlags | 0x10 | 0 |
| InFIFOSpace | 0x18 | 0x20 (32 free words) |
| OutFIFOWords | 0x20 | 0 |
| ErrorFlags | 0x38 | 0 |

The graphics-processor registers (Region Zero 0x8000 and up) have an undefined reset value in the manual; the driver clears the ones it uses, see [kernel-driver.md](../../software/rad1/kernel-driver.md#chip-initialisation). The software reset is distinct from a PCI reset, so a model needs both.

Unknown: the reset values of the RAMDAC and video-timing registers for the two chip variants as the board wires them, and the video clock control value after power-on that the kernel reads as "the console already ran" (README open question); would be settled by the TVP4020 manual's per-register reset tables read for those blocks, then by a register dump from a real card.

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

Software expectation (kernel handler): the stock driver enables bits 0, 1 and 7 (value 0x83), and its handler tests only those three; see [kernel-driver.md](../../software/rad1/kernel-driver.md#interrupts). The interrupt is a PCI interrupt on line A (software expectation, driver attach). Whether it is level or edge on the board is not stated by the manual's text read for this page; PCI interrupts are level-sensitive by the PCI specification (inferred).

## Error behaviour

Established for the chip (manual section 3.2.8): `ErrorFlags` (0x38, write a one to clear) records a write to a full input FIFO (bit 0), a read from an empty output FIFO (bit 1), mixing FIFO-space and register-space accesses wrongly (bit 2, message error), a direct or register write to the input FIFO while its DMA runs (bit 3), video FIFO underflow (bit 4), and further bits for output-DMA, master, overwrite and video-stream errors. The error interrupt (bit 3 of `IntEnable`) reports them. The stock driver clears the error flags before each read-back chunk and never enables the error interrupt (software expectation, [kernel-driver.md](../../software/rad1/kernel-driver.md#dma)).

Driver-visible failures: a timed-out wait logs "write dma int timed out" and reconnects the interrupt; a failed flash byte returns error 14, a timeout 22; a failed resource map returns an I/O error ([kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash)). A write beyond the 8 MiB framebuffer window from the flat-file node fails with a fault.

## Timing and ordering

- Software must wait for input FIFO space before a batch of graphics-processor writes: the driver polls `InFIFOSpace` against thresholds 10, 20, 32 and 100 words, and the PROM waits for 100 entries before initialising (software expectation; the register is at 0x18, established by the manual, which settles the earlier inferred reading).
- The write to `Render` starts a primitive; `WaitForCompletion` or a sync tag with the sync interrupt marks the end (software expectation).
- The write to `ByDMAControl` starts a bypass transfer, so it must be the last of the six bypass registers written (see the next section).
- Both PLLs (memory and pixel) must report lock before use: the driver polls the lock bit up to 500 times after enabling the memory PLL (software expectation, [kernel-driver.md](../../software/rad1/kernel-driver.md#chip-initialisation)). Video refresh is off while the pixel clock and timing change ([modes.md](modes.md#the-three-modes)).
- Flash: the standard unlock sequence, then data polling up to 0x80000 reads ([kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash)).

## Graphics processor register facts

From the TI/3Dlabs TVP4020 (Permedia 2) Programmer's Reference Manual (PDF page numbers, 323 pages); established for the chip, software use as marked. Offsets are Region Zero.

- `RectangleOrigin` (0x80d0) and `RectangleSize` (0x80d8): X or width in bits 0 to 15, Y or height in bits 16 to 31 (page 241). In the origin, X and Y are each a 12-bit two's-complement value and the other bits of each half are ignored (Table 5.5, page 73; page 241).
- `FBHardwareWriteMask` (0x8ac0, page 209): a plain 32-bit AND mask on every framebuffer write, an SGRAM write-mask feature; for hardware write-masking the manual says to put the mask here and set `FBSoftwareWriteMask` (0x8820) to all ones (section 4.3.3, page 41).
- `FBReadMode` (0x8a80, page 211): bit 9 is read source enable and bit 10 read destination enable, general framebuffer-read-unit controls and not a "send to host" bit; reading bit 10 as the host-directed read-back selector is a model approximation, not the manual's text, and awaits a live read-back capture.
- `WaitForCompletion` (0x8088, page 275): a write-only command that suspends the chip until all framebuffer writes have finished; it has no readable busy status.
- `TextureBaseAddress` (0x8580, page 260): bit 30 selects system memory against local buffer for the source.
- `Render` (0x8038): the primitive is in bits 7 to 6. A point or rectangle without the texture-enable bit draws a constant colour taken from `FBBlockColor` (0x8ac8) when the fast-fill bit is set, otherwise from `FBWriteData` (0x8830) when the logical-op mode's constant-write-data bit is set; with neither, the colour would come from the colour DDA fragment unit, for which this project holds no evidence (unknown). The trapezoid walks `StartXDom`/`D_X_Dom` (0x8000, 0x8008), `StartXSub`/`D_X_Sub` (0x8010, 0x8018) and `StartY`/`D_Y` (0x8020, 0x8028) as signed 16.16 fixed point and `Count` (0x8030) as a 12-bit scanline count (page 70, section 5.3.14; page 73, Table 5.5). The PROM's textport initialiser writes `D_Y` 0x10000 and `D_X_Dom` and `D_X_Sub` zero at mode set (IO6 PROM 6.156 standalone image, 0x11c16108 to 0x11c16110), which fits reading `StartY` and `D_Y` in 16.16 like the X axis (software expectation).
- A rectangle write is bounded by the framebuffer memory, not by the visible mode: rendering below the visible height (off-screen scratch, cursor storage) is routine on the chip. The stride is fixed by the mode's width, so only the X axis is bounded by the mode.
- Palette (0x4000 write address, 0x4008 data, 0x4018 read address): the public Linux `pm2fb` driver clears the palette by writing the write address once and then the data register three times (red, green, blue) per index for all 256 entries with no further address write, which only works if the chip advances the write index after each complete triple (inferred; the read address and read data behave symmetrically on the same evidence, and no traced access reads the palette back). The PROM textport path was seen writing 0x4008 1,536 times (observed, in a trace on an emulator model).
- The PROM's textport path (traced in an emulator run) writes `RasterizerMode` (0x80a0), 0x8c08, 0x8d80, 0x8f00 and 0x9300 once each, the bypass write mask at 0x1100, and the video timing range 0x3000 to 0x3078 including the screen base and stride; no read of any of them was seen and nothing here shows what the board does with them beyond storing them (observed).

Unknown: which register carries the caller's plane mask on the programmed-I/O rectangle path. The datasheet side reads `rect_pio_move` as writing the caller's 32-bit mask to `FBHardwareWriteMask` (0x8ac0) and found no driver write to `FBSoftwareWriteMask` (0x8820) at all, leaving whether 0x8820 stays at all ones open; [registers.toml](registers.toml) records 0x8820 as written all ones at init with the fill and copy paths putting the caller's mask there, and 0x8ac0 as all ones at init and 0x00ffffff afterwards. Both agree the chip's own rule (mask in the hardware register, software mask all ones) is the manual's; which assignment the driver makes would be settled by re-reading the mask stores in `rect_pio_move` and the fill and copy routines in `rad1drv.o`.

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

Software expectation: the driver always writes the byte mask 0x000f000f. What a closed lane does is the manual's reading (that byte of the edge word is left alone); no software exercises it. Completion raises `IntFlags` bit 7. Whether the transfer is held off while the input FIFO is full, and the effect of a transfer overlapping a render, are unknown; would be settled by the Hardware Reference Manual's DMA chapter read for that rule.

## Byte order

The chip's Region Zero registers are not byte-swapped; the manual describes a second, byte-swapped alias of the graphics registers at 0x10000 to 0x17fff, which the stock software never uses (established for the chip; the software never using it is a software expectation from the driver reads, see [README.md](README.md#region-zero)). Every Region Zero access is an aligned 32-bit load or store. The flash is byte-wide and the driver exclusive-ors every flash byte address and index with 3, which converts big-endian word layout to the lane the flash is wired to (software expectation; the lane wiring itself is inferred from that). Whether the Origin 200's PCI bridge swaps framebuffer pixel words on this board is unknown; would be settled by a framebuffer read back through the bridge on a real card, or by the PCI bridge's byte-swap rules in the chips repository.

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

Software expectation, from the driver's tables and loader (modes.md, kernel-driver.md): the framebuffer is 32 bits per pixel (8888) in 8 MiB; the pixel clock is 14.31818 MHz times M over N times 2 to the P ([modes.md](modes.md#clock-arithmetic)); line stride uses the 33-row partial-product table ([modes.md](modes.md#memory-width-partial-products)); the cursor is 64 by 64 at two bits a pixel; the start-up gradient uses the colour DDA at 9.11 fixed point. Rasteriser coordinates and deltas are 16.16 two's complement and the trapezoid line count is 12 bits (inferred; not rechecked against the held Programmer's Reference Manual on this pass, whose Appendix A register reference would settle it). The hardware plane mask is `FBHardwareWriteMask` with the software write mask all ones (inferred; the manual section was not rechecked on this pass; the driver's all-ones software mask is a software expectation). Bypass DMA 8-bit and 15-bit sources are staged and expanded through a texture copy ([kernel-driver.md](../../software/rad1/kernel-driver.md#dma)).

## Algorithms

The one computation is the PLL frequency formula and the mode-record arithmetic, in [modes.md](modes.md#clock-arithmetic). The flash programming algorithm is the generic two-cycle unlock sequence, described in [kernel-driver.md](../../software/rad1/kernel-driver.md#settings-sector-and-flash). No hash, checksum or packet filter exists on this board.

## Errata and driver workarounds

Quirks of the stock driver, none of them chip errata: [kernel-driver.md](../../software/rad1/kernel-driver.md#known-quirks-of-the-stock-driver). No chip erratum is documented in the manuals read; whether PsiTech worked around one is unknown, would be settled by PsiTech's own driver and release notes, which are not held (open question on PsiTech's software).

## Board wiring

Software expectation (driver attach) for the interrupt line, established by the product sheet for the rest: the board takes one PCI interrupt (line A in the driver), a 64 KiB byte-wide flash behind the expansion-ROM or second window, an HD-15 connector and 8 MB SGRAM. No GPIO, strap or pin assignment is published. Unknown: the board's interrupt pin routing on the Origin 200 slot and any strap settings; would be settled by a board photograph or schematic, none of which exists.
