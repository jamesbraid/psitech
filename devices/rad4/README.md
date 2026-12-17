# rad4: PsiTech RAD4 board identity and register map

The RAD4 is a PCI graphics card with an 8 MB framebuffer, a PLX PCI 9060-compatible bus interface and an IBM RGB561-compatible RAMDAC. Its PCI IDs are `12d1:0104`; the RAD4-KM variant, with keyboard and mouse connectors on the card, is `12d1:0105`. This page is the board's identity, address map and register summary. The register definitions are [registers.toml](registers.toml) and the generated table [registers.md](registers.md). The display modes and the configuration EEPROM are in [modes.md](modes.md), the X server and driver findings in [xserver-decode.md](xserver-decode.md), and what draws text on the board, and why there is no VGA path, in [text-console.md](text-console.md). It is not the SGI RAD audio chip (PCI `10a9:0005`) of the Octane and the PCI Digital Audio Board, whose analog audio and converters are on [the chips repository's RAD1 audio page](https://github.com/jamesbraid/chips/blob/main/devices/rad1/facts-outside-registers.md).

Behaviour (reset, interrupts, errors, ordering, the RAD4C-KM sheet): [behaviour.md](behaviour.md).

Every fact carries one of three ratings: **established** (a published document, or a shipped binary or driver read in full, cited), **inferred** (a reasoned reading: what the software assumes about the board where the read was partial, approximations, and emulator runs, which show model behaviour and not hardware) and **unknown** (nothing published or shipped decides it). `registers.toml` uses the same three grades, and each entry's doc text names its source.

## Sources

- PsiTech, *RAD4 Owner's Guide*, software revision 1.3, 15 November 1997: PCI IDs, product roles, host systems, patches, device nodes, RAD4-KM connectors. (A scanned copy was read page by page for this revision; it has no text layer.)
- PLX Technology, *PCI 9060 Data Sheet*, version 1.2, December 1995, and the *PCI 9054 Data Book*, version 1.0, for the bus interface.
- IBM Microelectronics, *RGB561 Architecture*, preliminary revision 1.1, 23 January 1995, for the RAMDAC.
- PsiTech, *RAD4C-KM Graphics Head* product sheet, RAD4-DS-1099.
- The PsiTech release 1.3k package for IRIX 6.5 (kernel driver, standalone X server, `rad4setres`, `rad4d`), read as binaries, graded from the code: established where a routine was read in full, inferred otherwise. Hashes are in [../../references/binaries.md](../../references/binaries.md).

No Linux, OpenBSD or NetBSD driver exists for the RAD4, and no board photograph, schematic, parts list or configuration-space dump has been found.

## Identity

| Fact | Value | Rating | Source |
|---|---|---|---|
| RAD4 PCI vendor and device | `12d1:0104` | established | owner's guide, installation example; driver registers the ID |
| RAD4-KM PCI vendor and device | `12d1:0105` | established | owner's guide, installation example; driver registers the ID |
| RAD4-KM role | same line with keyboard and mouse connectors, for the Origin 2000, which has none of its own | established | owner's guide |
| RAD4 and RAD4-KM share framebuffer, RAMDAC and register layout | yes | inferred | one guide section describes both; one driver attaches to both |
| Framebuffer size | 8 MB | established (the owner's guide describes "the RAD4's 8MB frame buffer"; the driver requests an 8 MiB mapping) | owner's guide; driver |
| Bus interface | PLX PCI 9060-compatible | inferred, high confidence | register offsets, the expansion ROM route to DMA registers, mailbox, interrupt and EEPROM bits all match the 9060 sheet |
| Exact PLX part suffix and board revision | not identified | unknown | |
| RAMDAC | IBM RGB561-compatible | inferred, high confidence | indexed access through four ports, index 0x20 to 0x22 used as the sync and PLL registers the specification names |
| Framebuffer controller, timing sequencer, address decode, write mask | board-local logic; chip type (ASIC, FPGA, discrete) | unknown | no board image or parts list |
| Dedicated drawing accelerator | none driven by any shipped software: the drivers and the X server write pixels only as CPU stores or as PCI 9060 DMA from host memory, and no command, blit, fill or line register is touched anywhere. The vendor calls the board "a software based graphics head" (owner's guide, "RAD4 Graphics Head"; RAD4C-KM sheet, Description). Evidence and the access inventory: [Is there a drawing engine?](#is-there-a-drawing-engine) | established (software never uses one; the vendor claim); inferred (none is fitted, since an unused engine would not show) | owner's guide; product sheets; driver and server |
| PCI revision, class code, subsystem IDs, BAR sizing | class `0x038000`, revision 2, BAR2 16 MiB and expansion ROM 8 MiB as the shipped RAD4-KM serial EEPROM image declares them. Subsystem IDs: the PCI 9060 data sheet (version 1.2, section 4.2, tables 13 to 17, page 38) lists configuration offsets `0x1c` to `0x2c` as reserved base-address slots that read 0, with no subsystem vendor or device register, so a card on that part reads 0 at `0x2c` | established (the image; the data sheet's table), inferred (a card carrying either, since the part is identified only as 9060-compatible) | [../../software/rad4/proms-and-kernel.md](../../software/rad4/proms-and-kernel.md#36500202-the-serial-eprom-image); no captured value from a real card exists |
| Board reference clock | 33 MHz | inferred | reproduces all 13 mode clocks, see [modes.md](modes.md) |
| Configuration EEPROM part | 93C46-compatible, 64 by 16 bits | inferred | the driver's command set matches the public part |

**Bounded negative for a controller or accelerator chip name.** Routes tried: the owner's guide (the archive copy's OCR text of all pages, and the page-by-page reading recorded above); the RAD4C-KM and RAD1 product sheets (text of both PDFs); the archived `psitech.com` pages for the home page, products, what's new, support, RAD1 and RAD4 (captures from February to November 2000, [INDEX.md](../../references/documents/INDEX.md)); and a string search of the shipped kernel driver, X server, display module, option ROM image and the two tools. The only part names found are the RAMDAC's: the driver is built from a source file named for the RGB561 and has an initialiser named for it, and the display module keeps a function named for a different RAMDAC (`install_bt463`), which [xserver-paths.md](../../software/rad4/xserver-paths.md) records as a leftover. No controller, framebuffer-logic or drawing-chip name appears, and no document gives a parts list. Not searched in this pass: period reviews and newsgroup message bodies (a list of newsgroup subjects that mention the board exists, with no text read from it). **What would settle it:** a board photograph or parts list, or a period review that names the part.

Later product: the RAD4C-KM (product sheet, October 1999) lists 8 MB VRAM, a programmable video clock to 200 MHz, an 8-bit overlay, 3 by 256 by 10-bit gamma tables, a 3 by 10-bit DAC and two 9-pin DIN keyboard and mouse connectors (established, the sheet). It gives no PCI IDs and no registers, and nothing here transfers to it.

## Is there a drawing engine?

**No software uses one, and nothing shipped or published names one.** Pixels reach the board as 32-bit stores through the mapped framebuffer or as bus-master DMA from host memory on channel 0 of the PCI 9060-compatible interface. The other board registers are the RAMDAC ports, the timing banks, the write mask, the board control word, the flash and, on the RAD4-KM, the keyboard controller. No command FIFO, blit, fill, line or pattern register exists in the software's view. Rating: established for what the software does (table below); inferred that the board carries no engine, because an engine nothing drives would not show. A driver written from this page loses nothing by treating the board as a linear framebuffer, a RAMDAC, a mask and a DMA channel. Addresses are text offsets in the IP27 and IP30 driver build and virtual addresses in the standalone server and display module (hashes in [binaries.md](../../references/binaries.md)).

| What was checked | Finding | Rating |
|---|---|---|
| Register addresses the driver can form | `rad4pciattach` (0xed4 to 0x1064) builds one block of pointers from the BAR2 mapping plus 0x800000: 0x800000 (twice), the four RAMDAC ports at 0x900000, 0x910000, 0x920000 and 0x930000, the timing banks at 0xa00000 (twice), 0xa01000, 0xa02000, 0xa03000 and 0xb00000, 0xc00000, the mask at 0xd00000, 0xe00000 (RAD4-KM) and the board control word at 0xf00000 (a write slot and a read slot). Elsewhere in the object the only constants that reach an address of 8 MiB or more are the 8 MiB framebuffer bounds in the map, read, write and detach routines, the keyboard controller's register offsets inside its block and the debug dump's descriptor-area addresses (a scan of every `lui`) | established for the pointers (read in full); inferred that no register is reached any other way, since the scan does not cover addresses computed from register values |
| Timing and RAMDAC programming | `set_video_timing` (0xb628) writes the board control word, the PLL and sync registers and the two loaders' banks and nothing else; the loaders (0xb7a8, 0xb940) store one 32-bit word per entry, with only the low eight bits ever non-zero | established |
| Pixel stores by the CPU | the rectangle helpers inside `rad4pcipoll`'s span (0x70e8, the shared fill at 0x7a08), the terminal's glyph drawing, `fill_fb` (0xc19c) with the bitmap-expansion routines at 0xbdf4 and 0xbf7c that it calls (one `sw` per set or clear pixel), and the early textport's fill (the routine the textport table lists at 0x13354: a `sw` per pixel down each row) | established for the routines read; the other early textport entries (0x13238 to 0x13a60) call nothing outside their own file and form no register address, which makes them inferred |
| Pixel stores by DMA | `rad4_rect_dma_move`, `_fill` and `_copy` build 16-byte descriptors at the top of board memory and start channel 0 through the expansion ROM window (offsets 0x100, 0x110 and 0x128); a fill replicates one host-built row, and a copy goes board to host and back in two legs ([kernel-driver.md](../../software/rad4/kernel-driver.md#rectangle-fill-and-copy-read-in-full)) | established. A board with a blitter would not need the host round trip: inferred |
| What the X server can touch | `Xradsgi` has one `mmap` call site, in `hfbInit` (0x488f84): offset 0, length width times height times 4 rounded up to 16 KiB, read-write, shared. `psitech.so` has one, at 0x3fcaa4f4, with the same shape. Both enumerate their `ioctl` call sites (39 and 31, which include terminal, STREAMS and socket controls as well as driver requests 101 to 140, two of them taking the request from a table; [xserver-paths.md](../../software/rad4/xserver-paths.md#1-where-each-driver-request-is-issued)), and none forms a register address. That the programs reach every register only through those requests is inferred: the driver also has read and write entry points on the board device (`rad4pciread`, `rad4pciwrite` at `0x2ad4`, which reject offset plus count of 8 MiB or more, so they reach framebuffer bytes only), and no scan of the programs' read and write calls on the board descriptor was made | established (the mmap sites and the ioctl call-site counts from the import table slots); inferred (no other route to a register) |
| The firmware paths | PsiTech's PROM and the option ROM draw by CPU stores into the same framebuffer ([text-console.md](text-console.md)) | established |

Nothing in this page decides whether the unidentified board logic (the framebuffer controller, the timing sequencer, the mask) is an ASIC, a programmable part or discrete chips. The bounded negative for a chip name above stands.

## Supported systems and releases

| Fact | Value | Rating | Source |
|---|---|---|---|
| Host systems | O2, Octane and Origin 200 and 2000 file servers; the Origin 200 uses the RAD4, the Origin 2000 needs a RAD4-KM for its first head because it has no native keyboard and mouse port; on the O2 and Octane a single RAD4 is an additional head | established | owner's guide, "RAD4 Graphics Head" and section 2 |
| Octane | listed as a host in the guide's description; the release 1.3k README says "not officially supported, call PsiTech" | established (both statements) | owner's guide; package README |
| IRIX releases | guide revision 1.3: IRIX 6.3 and 6.4 (Origin 200 and 2000: 6.4 build 02121744 or newer with the PCI rollup patch SG0001887); package release 1.3k: IRIX 6.5 | established | owner's guide; package install descriptions |
| SGI patches named | 2009 (O2 and Octane, merged server) and 2082 (Origin 200 and 2000, a six-second launch delay) | established | owner's guide, appendix D; package README |
| SGI patch release notes | 1887 is titled "PCI Rollup Patch" (the guide's Origin 2000 dependency). The 2009 release note covers O2 and IRIX 6.3 graphics fixes. The 2880 release note says it replaces 2082 and fixes a slow start-up with a third-party X server | established for what the notes say; whether 2009, 2082 or 2880 works with a given RAD4 package and board is unknown (never tested; would be settled by installing each with `inst` and launching the server) | SGI patch release notes read from recovered patch media |
| Earliest dated release | a Usenet announcement dated 1997-07-09 describes PsiTech Graphics Server release 1.2 with Origin 200 and Origin 2000 support and a bundled RAD4 plus X and OpenGL server | established for the message; a participant's announcement, not a specification | archived Usenet message |
| Vendor software in stock IRIX media | the held retail IRIX 6.5.5, 6.5.7 and 6.5.30 sets contain no RAD-named vendor X server, DDX, OpenGL core, diagnostic or downloadable payload; the stock `rad1pci` driver is the only RAD-named code and serves the RAD1 | established (negative result over the held media) | held IRIX installation sets |
| Driver builds | IP27 and IP30 kernels (one 64-bit object) and IP32 (a 32-bit N32 object), each with its own master file; the master files differ by one byte | established | package file list; object headers |
| Boards per system | the guide's change list says "increased number of RAD4 in a system to 16"; the 1.3k driver refuses a fifth board at attach | established (both); the difference is a release difference or a stale note: unknown | owner's guide, appendix A; driver attach |
| Slot and numbering | the software numbers boards by ascending PCI slot starting at 0 (the `-rad4 n` server option) | established | owner's guide, "Xservers file" discussion |
| How the machines list the card | O2 `hinv`: "Unknown Type PCI: Bus 0, Slot 3, Function 0, Vendor ID 0x12d1, Device ID 0x104 (RAD4) or 0x105 (RAD4-KM)"; Origin 200 and 2000 power-on text: "PCI slot x (x=5, 6 or 7) pci 010412d1 UNKNOWN" | established | owner's guide, hardware installation and section 2 |
| Prefetch on the Origin 2000 | the guide tells the installer to set the prefetch tunable to 0 there; the shipped default is 1 | established | owner's guide, Origin 2000 steps; driver master file |
| RAMDAC rating | "200 MHz RAMDAC" and "8 MB frame buffer" in the product description | established (claims of the guide) | owner's guide |
| Release changes (1.3) | new three-level PCI driver, DMA control tools, buffered server (beta), 1920 by 1080 monitor settings, gamma and sync settings, X-software move between screens | established | owner's guide, appendix A |

Known problems the guide lists for release 1.3: cursor trouble with a maximised window on the second head of an O2 or Octane (the keyboard and pointer redirection program), no GL on the merged server, no double buffering, stereo, genlock or sync with the native head (established).

## Resources the driver maps

The driver names its resources by the Bridge-family selector numbers: selector 8 is the first base address region (BAR0), selector 10 the third (BAR2) and selector 1 the expansion ROM (established; the numbering is that of public Linux Bridge code and the driver's own configuration read of BAR2 agrees).

| Resource | Use | Rating |
|---|---|---|
| BAR0, 128 bytes requested | PLX runtime registers: mailbox, interrupt control, EEPROM control | established (size requested); the register layout is established from the 9060 sheet |
| BAR2, 8 MiB requested | framebuffer at the bottom, board registers above it | established for the requested size. The driver forms pointers beyond the 8 MiB it requests, so inferred: BAR2 must be larger than the request; the real size is unknown |
| Expansion ROM, 8 MiB requested | aliases of the DMA channel registers; the driver asks for an 8 MiB window, so a smaller declared size does not satisfy it. The driver sets the enable bit (bit 0) of the card's expansion ROM base register in configuration space before use | established |
| BAR2 plus 0xe00000 (RAD4-KM only) | keyboard and mouse controller, sixteen registers 64 KiB apart; not a separate BAR | established (use), inferred (layout); see [km-controller.md](km-controller.md) |

Every access the driver makes to BAR0, BAR2 and the expansion ROM is an aligned 32-bit load or store, except the flash at BAR2 plus 0x800000, which it reads and writes a byte at a time with the bus region descriptor switched (established). The RAMDAC ports take their payload from the low eight bits of the store.

## BAR0: bus interface

Offsets follow the 9060 runtime register layout.

| Offset | Name | What the driver does | Rating |
|---|---|---|---|
| 0x14 | expansion ROM remap | writes a value with top byte 0xe1 at attach, never reads | established |
| 0x18 | local bus region descriptor | writes `0xf84303c3` at attach, selecting a 32-bit local bus | software expectation |
| 0x40 | mailbox | reads it at attach; nonzero means a firmware initialiser ran and the driver skips its own mode and RAMDAC setup; the driver writes zero to it at the end of every attach. Words 1 and 2 (0x44, 0x48) carry the keyboard and mouse device codes the firmware found, read only when word 0 is nonzero on a RAD4-KM | software expectation. The shipped serial EEPROM image loads zero into mailbox words 0 and 1, so a card with that image starts with zero (software expectation for the image, inferred for a card); who writes it on a real card is the option ROM, see [proms-and-kernel.md](../../software/rad4/proms-and-kernel.md) |
| 0x4c | mailbox word 3 | no shipped software touches it: the driver's only mailbox displacements from its BAR0 pointer are 0x40, 0x44 and 0x48, and the option ROM's recorded stores to BAR0 are 0x18, 0x40 and 0x6c ([model-needs.md](../../software/firmware/model-needs.md)). The 9060 has eight mailbox registers, 0x40 to 0x5c (data sheet section 4.4), so a model that keeps four is a superset of what software uses | software expectation (searched displacements; the driver was scanned for loads and stores through that pointer, not traced path by path) |
| 0x68 | interrupt control and status | ORs `0x50900` in at attach, with or without DMA; bits 8, 11, 15, 16, 18, 21 are the ones used | software expectation (layout), software expectation (use) |
| 0x6c | serial EEPROM control | clock bit 24, chip select bit 25, data to the EEPROM bit 26, data from it bit 27; the driver also sets the low nibble, the PCI read command of the DMA engines, to 0xc by default (6 and 0xe are the other values it accepts) | software expectation (bits and nibble) |

Bit 15 of the interrupt register is the local interrupt input. Frame events and DMA completion both reach the host through it: the driver enables the DMA interrupt only towards the 9060's local output and looks for the channel's bit 21 only after bit 15, so the output is inferred to be wired back to the local input, as the 9060 sheet suggests. The board's frame event drives the same input (inferred).

## Expansion ROM route: DMA channel 0

| Offset | Name | Rating |
|---|---|---|
| 0x100 | DMA channel 0 mode (`0x7c3`: 32-bit local bus, chaining, done interrupt enable) | established (offsets, 9060 Tables 47, 51, 57 and 9054 Tables 11-76, 11-80, 11-86); the route through the expansion ROM is established |
| 0x110 | descriptor pointer | |
| 0x128 | command and status | |

The board's DMA use, descriptor layout and byte order are in [xserver-decode.md](xserver-decode.md#dma), and the full driver reading, attach order, interrupt handler and ioctl table in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md).

## BAR2: framebuffer and board registers

| Offset | Name | Rating |
|---|---|---|
| 0x000000 to 0x7fffff | framebuffer, 32-bit pixels | software expectation |
| 0x800000 to 0x80ffff | parallel flash, 64 KiB in 128-byte sectors, used by driver requests 129 and 130 and the package's ROM programming tool | software expectation (use), inferred (part); see [kernel-driver.md](../../software/rad4/kernel-driver.md#eeprom-and-flash) |
| 0x900000, 0x910000 | RAMDAC index low and high byte | inferred |
| 0x920000 | RAMDAC data, single cycle, index auto-increments | inferred |
| 0x930000 | RAMDAC data, multi cycle | inferred |
| 0xa00000, 0xa01000, 0xa03000 | horizontal timing banks | software expectation (use and the bit rules the loader applies, [modes.md](modes.md#timing-words)); what the bits do in hardware inferred; depth at least 781 words, at most 1024 if the 4 KiB spacing is exclusive (inferred), otherwise unknown |
| 0xa02000 | pointer built but never written by the loader | unknown |
| 0xb00000 | vertical timing bank | software expectation (use and bit rules, [modes.md](modes.md#timing-words)); hardware meaning inferred; depth at least 1656 words, upper bound unknown |
| 0xc00000 | pointer built, never used in the driver | unknown |
| 0xe00000 to 0xef0000 | RAD4-KM keyboard and mouse controller registers | see [km-controller.md](km-controller.md) |
| 0xd00000 | pixel write mask | software expectation (use); software only ever masks the three groups of [Plane mask](#plane-mask-what-the-software-decides); the bit-to-plane wiring is unknown |
| 0xf00000 | board control and status | software expectation (use); physical effect unknown |

**Cursor position and hot spot.** The RGB561's cursor location registers (index 0x36 to 0x39) take the screen coordinate of the cursor's hot spot, as a 16-bit two's complement value with a valid range of -256 to +2047, screen (0,0) being the top left pixel; the hot spot registers (0x34, 0x35) say where the hot spot lies inside the 64 by 64 map, (0,0) being its upper left. The data sheet gives the location as the hot spot's screen coordinate (IBM RGB561 Architecture, preliminary revision 1.1, p. 22 and p. 38; established). That the chip subtracts the hot spot to place the map, so software writes the pointer's own position, is inferred from that wording. The cursor moves when the Y high register is written, which the specification says should be written last (p. 22 "Cursor Location" and p. 38 of the same data sheet; established for the part). PsiTech's driver does exactly that and applies no correction anywhere (established, whole functions read): `miPointerUpdate` in the standalone server (0x4e0704) hands the pointer's own x and y to the screen's move-cursor hook; that hook (`move_cursor`, 0x4889a8) forwards its arguments unchanged to `rad4_move_cursor` (0x489014), which issues request 115 with them; the kernel handler writes index 0x36 then x low, x high, y low, y high from the request, in that order, with no subtraction and no clamping; and the cursor image request (117, `hfbset_cursor`, 0x48a36c) loads the X cursor's own hot spot into 0x34 and 0x35. So the registers are not fed a hot-spot-corrected position. The chip keeps six bits of each hot spot register, so a hot spot of 64 or more is cut. **A negative position:** the driver writes the high byte as the arithmetic shift of the value, so -256 to -1 reach the register in the encoding the specification calls valid and place the hot spot left of or above the screen (inferred: the part of the cursor map beyond the hot spot then stays visible). The standalone server's pointer never leaves its screen, so a single head never sends one; on the buffered device a negative x keeps its sign in the remainder and goes to board 0. What the chip does below -256 or above +2047: **unknown** (the specification says only that bits 6 to 3 of the high byte are sign-extended internally and that writes to them are ignored). **What would settle it:** a published description of the part's behaviour outside the valid range.

Port numbering of the four RAMDAC ports in address order matches the RGB561's index low, index high, data and multi-cycle ports, which is inferred from how the driver uses them. They take the low eight bits of a store.

### Board control

Bit 5 (0x20) is cleared while the driver programs a mode and set afterwards, and its interrupt handler tests it through a stored pointer, which is why a search for the offset as a constant finds nothing (established). Bit 1 (0x02) asks for an interrupt at the next frame: the driver sets it, with a 400 ms fallback timer, when a palette or cursor update has to wait for the frame, its handler clears it when the frame arrives, and it clears it around every DMA transfer because during a transfer the handler services only DMA completion (software expectation). That the board raises a frame event only while bit 1 is set follows from that last point and is inferred. The saved control word the driver writes back can also carry bit 7 (0x80), set by a helper that looks like the keyboard and mouse controller's interrupt path (software expectation; role inferred). Whether the status in bit 5 is gated by bit 1 or only the interrupt is: unknown; no shipped software or published source depends on it, and it would be settled by the board's logic description or a schematic of the frame-event path, neither of which is held. A scan of the standalone server and `rad4d` finds no instruction loading the offset of this register as a constant, so they appear not to poll it; a scan misses offsets computed from a base. The keyboard and mouse controller's interrupt enable is bit 7 of this register (set while any enable is on).

The driver keeps a saved copy of the control word in its board structure (offset 0x88) and writes the register from it. Software expectation, read from the driver object: attach zeroes it (0x1098); the mode routine writes it with bit 5 clear (0xb650 to 0xb668) and at its end sets bit 5 and writes it again (0xb770 to 0xb794); the attach path taken when firmware already initialised the board sets the same bit (0x128c). Every other writer sets bit 1 (0x3424, 0x35bc, 0x37f8, 0x39ac, 0x3d04, 0x3ea8 and 0xa110, where palette and cursor updates wait for the next frame), clears it (the interrupt handler at 0x228, and 0x25ac, 0x2674 and 0x9d48) or sets or clears bit 7 (0xc84c, 0xc868). Every store to that offset was checked and none clears bit 5 again, so with one board the only control write with bit 5 clear after the first mode sequence is a mode routine's opening write. With two or more boards (the count rises per attach at 0x1f58) the open entry point also writes each board's saved word with bit 5 clear (0x6d58 to 0x6da0) and then the saved word back (0x6ddc to 0x6e1c). The mode-change request shows no lock or interrupt mask between its dispatch and its call into the mode routine (0x4170 to 0x420c); whether interrupts are masked there is unknown.

### Framebuffer pixel and plane mask

A pixel is a 32-bit word. The X server's depth-24 TrueColor and DirectColor visuals are defined with red, green and blue masks `0x00ff0000`, `0x0000ff00` and `0x000000ff` and shifts 16, 8 and 0, read directly from the server's data (software expectation). The RAMDAC configuration the driver writes selects 24-bit true colour from frame buffer A with no lookup, which reads the low 24 bits as direct colour (software expectation from the RGB561 window attribute table field layout; the RGB561 input format alone does not say how CPU word bits reach the RAMDAC pins). The top byte holds the overlay and window ID: the server's four-plane overlay visual draws into it with plane mask `0x0f000000` (software expectation); wiring the RAMDAC's window-ID inputs to that byte is inferred.

The server programs the write mask before almost every drawing operation: `0x0fffffff` once at screen start (read from the instruction words, not the `0x00ffffff` an earlier note gave), then `0x00ffffff` for ordinary colour and `0x0f000000` for the overlay, and it paints the window-type nibble with a rectangle fill under `0xf0000000`. A store therefore merges as `new = (old & ~mask) | (value & mask)`: that is the generic plane-mask convention, inferred. Partial masks come from the X server, programmed through request 120: `0x00ffffff` colour and `0x0f000000` overlay are ordinary drawing, `0xf0000000` is window-type painting, and `0x0fffffff` is start-up only (Xradsgi 0x48c5b4). The all-ones mask is set at attach, around DMA descriptor stores, and when the driver's CPU helpers restore the mask ([xserver-decode.md](xserver-decode.md) line 44, [kernel-driver.md](../../software/rad4/kernel-driver.md) line 50, [registers.md](registers.md) line 198), so a model that honours the mask on ordinary stores agrees with the software. The driver takes the mask live around a DMA upload (set before it, restored after the transfer completes) and opens it to `0xffffffff` only to store DMA descriptors, which are words of board memory (software expectation for the order, inferred for what the board does). Which mask bit reaches which board plane is unknown: the software divides the word into colour (bits 23 to 0), overlay (27 to 24) and window type (31 to 28) and nothing else decides it. No shipped server code tells window IDs apart by bits 27 to 24 (every window attribute request carries mask `0xf`, so the overlay nibble is ignored in the window ID), and the Kona-compatible GL libraries of the package never reach the driver; see [../../software/rad4/xserver-paths.md](../../software/rad4/xserver-paths.md#33-window-id-bytes-established).

One software quirk matters for anyone building a model: the X server draws Motif's greyed menu labels with a tiled fill that stores raw 4-bit tile values unshifted under the `0x0f000000` mask, while all its other overlay drawing shifts the index to bit 24. With a plain plane mask those labels leave the overlay transparent and the window behind shows through. Whether a real card does the same is unknown; a photograph of a 4Dwm menu on one would settle it.

### Plane mask: what the software decides

Every value any shipped program leaves in the mask register (software expectation, each read at its instruction):

| Mask | Set by | Site |
|---|---|---|
| `0xffffffff` | driver attach and around DMA descriptor stores; the server's start-up fill of the whole screen (request 119 with mask -1) | `hfbInit` 0x488f18 |
| `0x0fffffff` | `init_ramdac`, once per screen | 0x48c5b4 |
| `0x00ffffff` | `cfb32ValidateGC` for every drawable but an overlay window; the colour blit and span paths | 0x4aaf30; `rad4_putrect` 0x48a144 |
| `0x0f000000` | `cfb32ValidateGC` for an overlay window, with the foreground, background and plane mask shifted up by 24 bits in software; overlay blits, spans and clears | 0x4aaf10; `rad4_putrect` 0x48a098; `rad4_ValidateVisual` 0x48ebc4 |
| `0xf0000000` | the window-type paints | `paint_win_type` 0x48afd4, `repaint_win_type` 0x48c020 |
| `0xf0ffffff` | the colour rectangle-read request; the driver's DMA leg that reads the board never writes the mask register | `rad4_getrect` 0x489d94; `rad4CopyWindow` 0x48e674 |

The X plane mask of a graphics context never reaches the register: validation keeps it in software and programs one of the constants above. So the finest split any program makes is three groups: bits 23 to 0 (colour), 27 to 24 (overlay) and 31 to 28 (window type). **Answer:** the software needs mask bit n to gate pixel word bit n at group level, which is the generic plane-mask convention (inferred); the order of bits inside a group is invisible to every shipped program and therefore **unknown** (no shipped binary or published document decides it, and the RGB561's own VRAM bit mask registers at index 0x50 to 0x56, which the driver writes as zero, are signature-diagnostic masks and not this register: data sheet pp. 30 and 43, established). A model may use the identity mapping and document the choice. The same holds for DMA data, with the caveat in [xserver-decode.md](xserver-decode.md#dma).

### The top byte: overlay and window ID

The server divides the top byte into a window-type nibble (bits 31 to 28) and an overlay nibble (bits 27 to 24). The RGB561 side of that division is decided by the values the driver writes (datasheet pages in brackets; established for the part and for the driver's values, inferred for how the board wires memory to the chip's pixel pins):

| Pixel word bits | Software use | What the RAMDAC does with it as configured |
|---|---|---|
| 23 to 0 | colour, `0x00RRGGBB` | the frame buffer window attribute entry `0x36` selects 24 bits per pixel, true colour, buffer A, opaque (p. 47). In the 4:1 basic serializer mode (configuration 1 `0x2c`, p. 29) that format is the chip's pixel bits P23 to P0 (Table 9, p. 9), and with the RGB format bit set (configuration 3 `0x41`, p. 31) red is bits 23 to 16, green 15 to 8 and blue 7 to 0 (Table 16, p. 20) |
| 27 to 24 | overlay index | the overlay entry `0x31 \| start << 6` selects the 4-bit double-buffered overlay format, buffer A, index mode, transparency on (p. 48). In that format buffer A is the chip's P27 to P24 and buffer B is P31 to P28 (Table 9, p. 9; Table 17, p. 20). The driver fills all 16 entries of the overlay auxiliary table (AUX_OL_WAT, `0x0f00`) with the value `0x28`, which is CK = 1, UL = 0, OL = 1, GB = 0, XH = 0, OT = 0 (p. 46): overlay enabled, no underlay, gamma used, and the pair CK = 1, OT = 0 selects chroma key 0 with mask 0 as the transparency test. The mask is not part of that value: it comes from chroma key mask register 0 (index `0x0012`, p. 34), and `init_RGB561` writes `0x0f` there (and to `0x0013`) after zeros in `0x0010` and `0x0011` (`rad4pci.o` `0xb104` to `0xb154`), so overlay index 0 is transparent (pp. 46 and 21). The format choice is what puts the overlay at 27 to 24: the 4-bit overlay-and-underlay format would have put it at 31 to 28 |
| 31 to 28 | window type | not read as pixel data: with buffer A selected, P31 to P28 is the unused buffer B of the overlay. The window ID is a separate 8-bit chip input (W7 to W0; the four-to-one mode takes it from its own pins, Table 8, p. 8). The driver sets 8 logical window ID bits, 8 frame buffer ID bits and split IDs, which leaves no overlay ID bits (configuration 1, configuration 4 `0x45`, pp. 29 and 32), and addresses the frame buffer's 16-entry auxiliary table by ID bits 7 to 4 (configuration 4 bit 0; the overlay's auxiliary table gets no ID bits and all its entries are equal). Sixteen window types times 16 low-nibble values fill the 256-entry attribute table exactly as the server's type table does |

What the software needs beyond the chip's side: the type nibble the server paints at bits 31 to 28 has to arrive as window ID bits 7 to 4, because the attribute table is indexed by the type shifted left four and the server's requests all ignore the low nibble (mask `0xf`, [xserver-paths.md](../../software/rad4/xserver-paths.md#33-window-id-bytes-established)). Software expectation, inferred. Which pixel bits reach window ID bits 3 to 0, whether the card stores a window ID anywhere but in those pixel bits (a separate 8-bit plane at 1920 by 1080 would need 2,073,600 bytes more, and the 32-bit pixels already fill 8,294,400 of the 8,388,608 bytes of the 8 MB memory), and how memory data lanes are wired to the chip's 200 pixel pins (Table 8 shows pixel A's top byte on pins 120 to 127, not 24 to 31) are **unknown**: no shipped software or published source depends on them. The server writes the window ID's low nibble as don't-care by construction.

Further values the server programs (observed in a run of IRIX 6.5.30 on an emulator model after the X server started, so they are the server's own writes and not reset values; software expectation for the hardware): the overlay and overlay-auxiliary segment registers (index 0x0007 and 0x0009) stay at 0, which matters because the split window-ID configuration leaves no ID bits for the overlay, so those registers pick the single overlay attribute entry used for every pixel; overlay attribute entry 0 reads 0x071 (colour table start 1, double-buffered 4-bit overlay, buffer A, index mode, transparency on), every overlay-auxiliary entry reads 0x28, chroma key 0 (index 0x0010) reads 0x00 and its mask (0x0012) 0x0f, so overlay value 0 is transparent and matches the server's advertised transparent pixel (the server lists a 4-plane PseudoColor overlay visual, number 0x22, layer 1). The frame-buffer attribute table is loaded in blocks of 16 identical entries (entries 0x40 to 0x4f hold 0x036, true colour; 0x00 to 0x0f hold 0, 8-bit index), covering 8-bit index with colour table start 0 to 3, 24-bit true colour, 8-, 12- and 16-bit true colour and 8-bit grey scale, none with buffer select set. With the Icon Catalog's window menu posted, 28,793 words inside the menu rectangle held overlay values 1, 2, 9, 0xa and 0xb in bits 27 to 24 with bits 31 to 28 zero and the colour bits unchanged. Unknown (the specification does not say): which value a 4-bit overlay in buffer B compares with the chroma key, how the chroma-key selection that compares with 0xff applies to 4-bit data, and whether the missing attribute-table address bits come from the segment registers (pp. 4, 15 and 32) or are zero-padded (the note on p. 29); the readings agree while the segment registers are 0, as the server leaves them. The server never selects buffer B.

## RAMDAC registers the software uses

The RGB561 is reached through the four BAR2 ports as an indexed register file. The RAMDAC's own registers are the public specification's; the ones the software touches are:

| Index | Use | Rating |
|---|---|---|
| 0x20 | sync control: the mode routine writes 1 (blanking pedestal on), or 0x23 (pedestal, composite sync on green and the HSYNC pin forced on) when the EEPROM selector field is 2; bit decode in [modes.md](modes.md#sync-control-register) | established (register, values and decode: data sheet p. 35) |
| 0x21 | PLL VCO divider M (bits 5 to 0, plus 65) and frequency range PFR (bits 7 to 6) | established (data sheet p. 36) |
| 0x22 | PLL reference divider N (bits 4 to 0) | established |
| 0x30 | cursor enable (bit 0) | established |
| 0x34, 0x35 | cursor hot spot x, y, six bits each | established |
| 0x36 to 0x39 | cursor position, 16-bit signed x and y | established |
| 0x2000 to 0x23ff | cursor pixel map, 64 by 64 two-bit pixels, leftmost pixel in bits 7 to 6 | established |
| 0x0a10 to 0x0a1f | cursor colour table; pixel value 0 is transparent, 1 to 3 select entries 0x0a11 to 0x0a13; each entry is three bytes, red first (inferred, from the driver's palette upload) | established (layout) |
| 0x1000, 0x1400 | frame-buffer and overlay window attribute tables | established |
| 0x0e00, 0x0f00 | the two 16-entry auxiliary tables | established |
| 0x3000, 0x3400, 0x3800 | red, green and blue gamma tables, 256 entries of 10 bits | established |
| 0x4000 to 0x43ff | colour look-up table | established |

**The full index map (established for the part, IBM RGB561 Architecture, preliminary revision 1.1, p. 27, Table 20).** An index outside these ranges is reserved. Entries marked multi-cycle go through the fourth port in two cycles (window attribute and gamma tables) or three (colour tables); the rest go through the single-cycle data port.

| Index | Content | Cycles |
|---|---|---|
| 0x0000 | revision level, read only | 1 |
| 0x0001 to 0x0005 | configuration 1 to 4 and the interleave control | 1 |
| 0x0006 to 0x0009 | frame-buffer, overlay, auxiliary frame-buffer and auxiliary overlay window attribute segment registers | 1 |
| 0x0010 to 0x0013 | overlay chroma key 0 and 1, and their masks | 1 |
| 0x0020 to 0x0022 | sync control, PLL VCO divider, PLL reference divider | 1 |
| 0x0030 to 0x0033 | cursor control, cross-hair control, cursor blink rate, blink duty cycle | 1 |
| 0x0034 to 0x0039 | cursor hot spot x and y, cursor location x low, x high, y low, y high | 1 |
| 0x0040 to 0x0047 | scissor start and end, x and y, low and high bytes | 1 |
| 0x0048 to 0x004e | cross-hair x and y (low and high), pattern colour, horizontal and vertical pattern | 1 |
| 0x0050 to 0x0056 | VRAM bit mask registers 1 to 7 | 1 |
| 0x005f | DAC control | 1 |
| 0x0060 to 0x0065 | MISR registers 0 to 3 (read), DAC comparator output (read), MISR status (read) | 1 |
| 0x0082 | divided dot clock | 1 |
| 0x0a10 to 0x0a17, 0x0a18 to 0x0a1f | cursor colour table, cross-hair colour table | 3 |
| 0x0e00 to 0x0e0f, 0x0f00 to 0x0f0f | auxiliary frame-buffer and auxiliary overlay window attribute tables | 1 |
| 0x1000 to 0x10ff, 0x1400 to 0x14ff | frame-buffer and overlay window attribute tables | 2 |
| 0x2000 to 0x23ff | cursor pixel map, 1K by 8 | 1 |
| 0x3000 to 0x30ff, 0x3400 to 0x34ff, 0x3800 to 0x38ff | red, green and blue gamma tables, 256 by 10 bits | 2 |
| 0x4000 to 0x43ff | colour look-up table, 3 by 1K by 8 | 3 |

Every other index is reserved: 0x000a to 0x000f, 0x0014 to 0x001f, 0x0023 to 0x002f, 0x003a to 0x003f, 0x004f, 0x0057 to 0x005e, 0x0066 to 0x0081, 0x0083 to 0x0a0f, 0x0a20 to 0x0dff, 0x0e10 to 0x0eff, 0x0f10 to 0x0fff, 0x1100 to 0x13ff, 0x1500 to 0x1fff, 0x2400 to 0x2fff, the gaps between the three gamma tables, 0x3900 to 0x3fff and 0x4400 to 0x7fff. The data sheet does not say what a read or write of a reserved index does; every index the shipped software uses is inside the ranges above (software expectation), and an emulator author must choose a behaviour and document it (unknown: no shipped software or published source depends on it). This map was read from an optical character recognition of the scanned page, so each range was cross-checked against the registers the driver uses.

The complete ordered list of the general initialisation, with every register decoded, is in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md#initialisation-of-the-ramdac-in-order). In short, initialisation values the driver writes (decoded with the public specification): configuration 1 `0x2c` (4:1 basic serializer, eight overlay bits, eight window-ID bits), configuration 2 `0x19` (on-chip PLL and RGB outputs on, reference clock input, cursor location latching), configuration 3 `0x41` (non-interlaced RGB order, serial clock on, synchronous cursor and scissor updates), configuration 4 `0x45` (split window IDs, eight frame-buffer window-ID bits, upper-bit auxiliary table addressing), frame-buffer window table entry `0x36` (24 or 30-bit true colour, buffer A, opaque), auxiliary frame-buffer table entry zero (gamma enabled) and cursor control `0x60` (cursor and cross-hair disabled). Rating: established that the driver writes these values (established); the meaning of each is the public specification's (established for the RGB561 part, inferred for the board). Which RGB561 revision is fitted and how the board wires the RAMDAC's pixel and window-ID pins: unknown.

The multi-cycle port loads every table with more than one byte per entry: two cycles for a window attribute or gamma entry (bits 9 to 2, then bits 1 to 0 in bits 7 to 6) and three for a colour or cursor table entry. The index advances once per complete entry, and writing either index register restarts a partial entry (established, RGB561 specification pages 1 and 4). The cursor colour table and the colour and window-attribute tables all go through that fourth port (BAR2 0x930000); the driver points the index at one entry, issues the writes of that entry with no index write between them, then re-points the index at the next entry instead of relying on the auto-increment (software expectation). The cursor position registers' high byte reads back the sign in its middle bits whatever was written (RGB561 specification; established for the part); cursor and cross-hair blinking (the blink-rate and duty-cycle registers) is not used by any shipped software, and the cursor colour order within a three-byte entry follows the driver's palette helper (red, green, blue) without independent confirmation (inferred).

## Colour output chain and gamma

In short: yes, the RAMDAC applies its gamma tables to every pixel whose window attribute selects them (everything but the cursor), and the driver's window table entries select them (datasheet pp. 1 to 3, driver initialisation). What ramp is loaded after the X server starts is unknown, and no desktop frame capture is held, so whether any frame was taken with a non-identity ramp cannot be said.

Ratings as above. Datasheet pages are the printed pages of the IBM RGB561 architecture preliminary revision 1.1 (23 January 1995); the Library copy is image-only, so these were read from page images.

- **established (datasheet pp. 1 to 3).** The RAMDAC has three 1K x 8 colour tables (bypassed in grey-scale and true-colour modes), three 256 x 10 gamma tables ("display colour enhancement", can be bypassed) and a cursor table of 12 to 24 RGB 8/8/8 entries for the cursor and cross-hair. The gamma tables' output drives the three DACs. Gamma tables "are always bypassed when cursor pixels are displayed", so the cursor bypasses gamma and everything else, overlay included, passes it when the window's attribute selects it.
- **established (datasheet p. 3).** The gamma table address is the 8-bit colour. When the tables are bypassed the 10-bit output is the 8-bit input in the top eight bits with its two top bits copied into the two low bits, that is c << 2 | c >> 6.
- **established (driver code, `software/rad4/kernel-driver.md`).** The driver's own start-up "identity" ramp writes entry i as i << 2 (first cycle i, second cycle 0), so its white is 0x3fc, three steps under the datasheet's bypass white of 0x3ff. A model that treats the start-up ramp and the bypass as the same function is off in the low two bits.
- **established.** Component depth is 8 bits: the pixel is a 32-bit word with the 24-bit true-colour masks 0x00ff0000, 0x0000ff00 and 0x000000ff, the server treating bits 27:24 as the overlay and 31:28 as the window type (inferred, `software/rad4/xserver-paths.md`); the window attribute entries the driver writes select 24-bit true colour from buffer A with gamma used (the auxiliary tables' "gamma used" bit is set). The widest the server offers is therefore 8 bits a channel in, 10 bits out of the gamma tables, and the DACs are 10-bit (RAD4C-KM product sheet: 3 x 10-bit DAC, 3 x 256 x 10-bit gamma).
- **inferred.** The IRIX `gamma` command works through the XSGIvc extension (see the odsy repository's record of its code), which the RAD4's standalone server is not known to implement; the card's start-up script runs `gamma 1.0` against the native display (`:0`) for the second-head case, and the board's own gamma control is `rad4setres -gamma` (ioctl 127, writes the same 10-bit values to all three tables). No program in the package reads `/etc/config/system.glGammaVal` (string scan of the server, module, `rad4d`, `rad4_X_knp` and `rad4setres`). The power curve `rad4setres` computes has undecoded scale constants (**unknown**, `software/rad4/xserver-paths.md` section 5): a read of its constant pool settles it.
- **observed (emulator model, not hardware).** After the X server started, reading the tables back showed all three gamma tables loaded with entry i equal to i times 4, a linear ramp, at the login greeter and on the desktop, with every frame-buffer auxiliary entry at 0 (gamma in use); at the 10-bit DAC that differs from bypass only in the two low bits. The first-cycle value i with second cycle 0 is the encoding the driver's own start-up ramp uses.
- **unknown, for the board itself.** What ramp a RAD4 shows by default after the X server starts: the driver's identity ramp is loaded only when the firmware mailbox was zero (no firmware initialiser ran), and the server's colormap code was not read for a gamma step. Test: read the gamma tables back through the RAMDAC index 0x3000 after a server start.

## RAD4-KM controller

Under device `0x105` the driver also initialises a keyboard and mouse controller, exposed as `/dev/rad4_kbd` and `/dev/rad4_pntr`, separate from the system's own devices. It sits in BAR2 at 0xe00000, sixteen registers 64 KiB apart, and matches the SCN2681/SCC68681 dual UART index for index; that the card carries that part or a compatible one is inferred. The driver resets each channel with the PS/2 reset command and assigns keyboard or mouse from the reply, whichever channel it is on. The board-level interrupt enable is bit 7 of board control. The register map is in [registers.toml](registers.toml) and the full reading in [km-controller.md](km-controller.md). The connector type and the controller part are unknown. Everything else about the `12d1:0105` identity (the BAR2 layout, the RGB561-compatible RAMDAC, the timing banks and the DMA path) is taken from the `12d1:0104` board: the driver attaches both identically apart from this controller block (software expectation), and the owner's guide presents them as one line, but no `0105` configuration capture, board image or parts list exists, so the sharing is **inferred**, not established for the KM board.

## Limits

- Subsystem IDs of a real card: inferred to read 0 (the PCI 9060 has no such registers, data sheet page 38); no captured value exists. Revision, class code and BAR sizes are what the shipped serial EEPROM image declares, not a card's own values. The reset values of the PLX part's own registers are in the data sheet's tables (version 1.2, section 4); reset behaviour of the board-local registers (BAR2 plus `0xa00000` and up), and cold, warm and PCI reset: unknown. Smallest test, read-only, needing a card: a configuration-space read of offsets `0x00` to `0x3c` before any driver loads, then reads of the board control word at `0xf00000` and the mask register at `0xd00000`; whether a read of those two has a side effect is itself unknown, so the configuration read comes first.
- Timing bank depths: bounded, not decided (at least 781 horizontal and 1656 vertical words, [modes.md](modes.md#timing-words)). Unknown: no shipped software or published source depends on the depth beyond the largest count any driver mode writes. Would be settled by the timing logic's part numbers or schematic, or by reading a bank back past its last written word on a board. The board's frame rate: unknown. The timing words' bit rules and a reading of them are in [modes.md](modes.md#timing-words).
- The mailbox's producer and power-on value on a real card: unknown.
- More than one card in a machine: not examined in the driver.

## Review note

Independent review, 2026-11-21 (not the author). Checked: the start-up gamma loop (index 0x3000, 0x3400, 0x3800; the entry index on the first cycle and zero on the second, 256 entries, only when the mailbox word is zero), the `0xf84303c3` descriptor value and the 0x7c3 DMA mode constant in the driver, and the shipped serial EEPROM image (the file is an S-record text; decoded values match [../../software/rad4/proms-and-kernel.md](../../software/rad4/proms-and-kernel.md)). Fixed: the colour-chain bullet about the `gamma` command still carried the retired "software expectation" rating; it is inferred, since it rests on a name and a script line. The datasheet page citations (RGB561, PLX 9060) were not re-read.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [BAR0](#bar0-bus-interface), [BAR2](#bar2-framebuffer-and-board-registers) and [registers.md](registers.md#registers) |
| reset values | [Reset values](behaviour.md#reset-values) |
| bring-up sequence | [Attach sequence](../../software/rad4/kernel-driver.md#attach-sequence-in-order), [mode programming](modes.md#mode-programming-sequence) and [EEPROM and startup](modes.md#configuration-eeprom-and-startup) |
| interrupts | [Interrupts](behaviour.md#interrupts) |
| DMA and descriptor formats | [DMA](xserver-decode.md#dma) |
| byte order | [Byte order](behaviour.md#byte-order) |
| error behaviour | [Error behaviour](behaviour.md#error-behaviour) |
| timing and ordering | [Timing and ordering](behaviour.md#timing-and-ordering) |
| revision differences | [Revision differences](behaviour.md#revision-differences) |
| software expectations | [Kernel driver](../../software/rad4/kernel-driver.md), [X server paths](../../software/rad4/xserver-paths.md) and [firmware](../../software/rad4/proms-and-kernel.md) |
| pixel formats and arithmetic | [Pixel formats and arithmetic](behaviour.md#pixel-formats-and-arithmetic) |
| algorithms | [Algorithms](behaviour.md#algorithms) |
| errata and driver workarounds | [Errata and driver workarounds](behaviour.md#errata-and-driver-workarounds) |
| board wiring | [Board wiring](behaviour.md#board-wiring) |

Checklist: complete
