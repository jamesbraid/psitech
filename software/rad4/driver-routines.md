# rad4pci: the driver's routines, grouped

What each routine of the RAD4 kernel driver does, in the groups the object falls into, with the register stores of each group. The request-by-request view is the table in [kernel-driver.md](kernel-driver.md#request-handlers-by-address); this page covers the other routines. Every entry names the object, `rad4x-1.3k/var/sysgen/boot/rad4pci.o` (the Origin 200 and Octane-class build), and addresses inside it. Ratings are the project's: **Established** is a routine read in full, **Inferred** a reading from its call list, constants and stores, with what was not read said in the entry. **Observed** and **software expectation** are as in [AGENTS.md](../../AGENTS.md), and so are **approximation** and **unknown**.

The pointer block that the register stores go through is described in [kernel-driver.md](kernel-driver.md#register-pointer-block-layout): block +16 and +24 are the RAMDAC index ports, +32 and +40 the data ports, +56 to +88 the timing banks, +104 the plane mask, +112 the keyboard controller and +120 board control.

## Registration, attach, detach and the four entry points of a node

These routines own the board record and its pointer block. They store to BAR0 only at attach (offsets 0x14, 0x18, 0x6c, 0x40 and 0x68, listed in [kernel-driver.md](kernel-driver.md#attach-sequence-in-order)) and reach every other register through the block.
- `rad4pciinit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2444
  **Established.** registers the driver with `pciio_driver_register` twice at 0x2480 and 0x24b4 (once
  for each of the two device IDs the attach page lists), and `cmn_err` reports a failure; it then
  selects the DMA mapping flags, 0x420 with `rad4pci_enable_prefetch` set and 0x20 otherwise, into
  `.sbss`. No board register is touched.
- `rad4pciattach` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x47c
  **Established.** builds the board record and the register pointer block (stores from 0xed4 to
  0x1098), maps BAR0, BAR2 and the expansion ROM with `pciio_piotrans_addr` at 0xa00 and 0xa94 and
  `pciio_piomap_addr` as fallback, then stores `0xe1000000` to BAR0 +0x14 at 0xb80, `0xf84303c3` to
  +0x18 at 0xc60 and the DMA read command nibble to +0x6c at 0xcc4, and ORs 0x50900 into +0x68 after
  `pciio_intr_connect`. With mailbox zero it runs `init_duart`, `seprom_read`, `set_video_timing`
  and `init_RGB561`; the order is in the attach page.
- `rad4pcidetach` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2178
  **Inferred.** tears the board down and calls `device_info_get`, `sleep_lock`, `ddi_lock`,
  `pciio_intr_disconnect`, `pciio_intr_free`, `pciio_dmamap_free` twice, `hwgraph_vertex_destroy`
  twice, `untimeout`, `kmem_free` six times and `ddi_unlock`, which mirrors the allocations of the
  attach routine. The call list is read; no store through the pointer block appears in the call
  sequence.
- `rad4pcihalt` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x3d0
  **Inferred.** runs at shutdown: for each board, counting the board counter in `.sdata` down at
  0x3dc, it clears bit 10 of the record word at +256 (the mask `0xfffffbff` at 0x410) and zeroes the
  word at +296 at 0x44c. No pointer-block load appears, so no register is stored; which state those
  two words hold is read only from the stores.
- `rad4pcimap` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2ea0
  **Established.** handles the map entry: `device_info_get` at the start, error 5 when offset or
  length is not a multiple of 0x4000, 0x1c when too large, and `v_mapphys` of BAR2 plus the offset
  on the board device; the buffered device maps the host shadow instead. Calls `cmn_err` for each
  error.
- `rad4pciunmap` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x3110
  **Established.** returns zero without touching anything: the whole body is a zero stored to its
  result slot at 0x3120 and loaded back.
- `rad4pciopen` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x6b78
  **Inferred.** opens a node by its kind and calls, in order of appearance, `device_info_get`,
  `phalloc`, `rad4_tty_init`, `rad4_tty_key_init`, `gl_setporthandler` and `rad4_open_serial`, with
  `cmn_err` on three error paths. The attach page reports that on the buffered device it clears bit
  5 of every board's control register when more than one board exists. The call list is read; the
  branch each call belongs to was not traced.
- `rad4pciclose` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x6874
  **Inferred.** closes a node by its kind and calls `device_info_get`, `tp_init` twice,
  `rad4_tty_close`, `phfree`, `gl_setporthandler` and `rad4_close_serial`, with `cmn_err` on three
  error paths. The call list is read; which branch each call belongs to was not traced, and the
  register effect is that of `rad4_close_serial`.
- `rad4pcipoll` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x6f84
  **Inferred.** reports a keyboard or pointer node readable: calls `device_info_get` at 0x6fec, tests
  the event mask against 0x41 at 0x7060 and calls `rad4_any_kybd_input` at 0x7070 for the keyboard
  queue; it clears the returned event field with the store at 0x7058 and touches no register.
- `rad4pciread` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2cb8
  **Inferred.** reads by node kind and calls `device_info_get` first, then `rad4_read_serial` for a
  keyboard or pointer node, `rad4_read_tty` for the terminal and the rectangle helper in the
  object's own code (0x2cb8 to 0x2ea0); `cmn_err` reports an unsupported kind. The call list is
  read, not every branch.
- `rad4pciwrite` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2ad4
  **Inferred.** writes by node kind and calls `device_info_get` first, then `rad4_write_serial` for a
  keyboard or pointer node, `rad4_write_tty` for the terminal and the rectangle helper in the
  object's own code (0x2ad4 to 0x2cb8); `cmn_err` reports an unsupported kind. The call list is
  read, not every branch.
- `rad4pciioctl` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x3138
  **Established.** bounds the request at 40 after `userabi` at 0x315c and `device_info_get` at 0x319c
  and jumps through the table at .rodata +0x6d0 at 0x32e0; the effect of every case is in the
  request table of the driver page. Kinds 1, 2 and 4 are routed at 0x3274 to 0x329c to their own
  code (the break request on a keyboard or pointer node, the termio requests on the terminal) and
  kind 3 is the buffered device.
- `bigx_to_func` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2510
  **Established.** is a timer callback of the buffered path that stores zero through its first
  argument at 0x2524, clearing a flag the waiter polls; it calls nothing.
- `rad4_to_func` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2538
  **Inferred.** is the 400 ms fallback timer callback. For the LUT it logs with `cmn_err` (0x2568),
  takes the interrupt lock at 0x257c, clears bit 1 of the board-control shadow (block +136, mask -3
  at 0x25ac) and stores it through block +120, then calls `load_lut` at 0x25e0; the window-ID branch
  does the same with `load_wid` at 0x26a8; a third branch signals the DMA waiter with `sv_signal` at
  0x26d4 and reconnects the interrupt with `pciio_intr_disconnect` and `pciio_intr_connect`.

## RAMDAC, timing and framebuffer set-up

These routines take the pointer block and write the RGB561 index and data ports (block +16, +24, +32 and +40), the timing banks (+56, +64, +80 and +88) and board control (+120). The values and their meaning are in [modes.md](../../devices/rad4/modes.md).
- `init_RGB561` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xb060
  **Established.** writes the RAMDAC's start-up configuration through the single-cycle data port and
  then the multi-cycle tables (auxiliary tables, window attribute tables, cursor colours), taking
  the index and data pointers from block +16, +24, +32 and +40 at 0xb074, 0xb080 and 0xb090; the
  register list is the table in the attach page.
- `dump_561` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x99dc
  **Inferred.** is a debug dump: for 16 index values (bound 16 at 0x99f0) it stores the index to block
  +16 at 0x9a14 and block +24 at 0x9a34, reads block +40's data port twice at 0x9a44 and 0x9a58 and
  prints the pair with `cmn_err` at 0x9a74. It writes no data.
- `load_lut` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x9aa8
  **Inferred.** loads the colour table: stores index 0x4000 to `rgb561_index_lo` at 0x9ad8 and 0x40 to
  `rgb561_index_hi` at 0x9ae8, then writes three bytes of each of 1024 shadow words (record +2440,
  loop bound 1024 at 0x9af4) to `rgb561_data_multi` at 0x9b24, 0x9b4c and 0x9b70.
- `load_wid` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x9ba0
  **Inferred.** loads the frame buffer window attribute table: stores index 0x1000 to
  `rgb561_index_lo` at 0x9bd0 and 0x10 to `rgb561_index_hi` at 0x9be0, then writes two bytes of each
  of 256 shadow words (record +6544, loop bound 256 at 0x9bec) to `rgb561_data_multi` at 0x9c1c and
  0x9c44.
- `set_video_timing` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xb628
  **Established.** clears bit 5 of board control and programs the PLL bytes at index 0x21 (0x21 stored
  at 0xb678, data at 0xb698 and 0xb6ac), then calls `load_vert_video_timing_ram` at 0xb6dc and
  `load_horiz_video_timing_ram` at 0xb714; the order is in the programming-order paragraph of the
  modes page.
- `load_vert_video_timing_ram` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xb7a8
  **Established.** fills the vertical timing bank one 32-bit word per entry at a 4-byte stride; it
  takes the bank pointer from block +88 at 0xb7e8 and the six timing numbers from its arguments,
  saved as halfwords at 0xb7b8 to 0xb7dc. The word rules are in the timing-word section of the modes
  page.
- `load_horiz_video_timing_ram` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xb940
  **Established.** fills the horizontal banks the same way, reading the bank pointers from block +56,
  +64 and +80 at 0xb998, 0xbb50 and 0xbc9c; the word rules are the same as the vertical loader's.
- `fill_bits` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xbdf4
  **Inferred.** is called by `fill_fb` at 0xc30c and has no callees: a loop shifts a bit left from 1
  up to the bound 129 (0xbeb4, 0xbec0), stores words through a computed pointer at 0xbeac and keeps
  three counters in its frame. The README attributes it to the bitmap expansion `fill_fb` uses; no
  register is stored.
- `shade_bits` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xbf7c
  **Inferred.** is called by `fill_fb` at 0xc2ac and 0xc2dc and has no callees; it stores through a
  computed pointer at 0xbf40 and 0xbf4c with two loop counters and touches no register. Its role
  beyond writing words to the buffer `fill_fb` gives it was not read.
- `fill_fb` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xc19c
  **Inferred.** clears the framebuffer by CPU stores through the BAR2 mapping, one row at a time (the
  store at 0xc244), then calls `shade_bits` at 0xc2ac and 0xc2dc and `fill_bits` at 0xc30c with
  fixed rectangle numbers (208, 45, 70, 38 at 0xc290 to 0xc2a4) and the grey constants 0x404040 and
  0x603030 at 0xc2f0 and 0xc324; the attach page calls it the clear. What the rectangles draw was
  not decoded.

## Rectangle transfers, DMA and the buffered device

The CPU paths store to BAR2 through the mapping at record +56 and never through the pointer block; the DMA paths store descriptors into the top of board memory and start channel 0 through the expansion ROM window. The descriptor format and the start sequence are in [kernel-driver.md](kernel-driver.md#dma).
- `rad4_pio_move` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x2840
  **Inferred.** is a CPU copy loop with the limit 0x3fff at 0x2854 and the chunk 0x4000 at 0x2898, one
  store through a computed pointer at 0x29b4 and `delay` called at 0x2aa4; it reaches no register
  through the pointer block. That it moves pixel words to or from BAR2 is from its use by the
  rectangle helpers, not from a full read.
- `rect_pio_move` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x70e8
  **Inferred.** is the CPU rectangle read and write: it calls `copyin` and `copyout` for the caller's
  data, `sleep_lock` and `sleep_unlock` twice each for the two board locks and `cmn_err` three times
  on bad arguments, and it is the target of the call at 0x5620 in request 121.
- `rect_bigx_move` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x7400
  **Inferred.** moves a rectangle for the buffered device and calls `sleep_lock` and `sleep_unlock`
  five times each, `drv_usectohz` and `itimeout` once, and four routines in the object's own code;
  requests 118 and 121 call it on kind 3 at 0x5678 and 0x55d8. Whether the data goes to the host
  shadow only or to the board too was not read.
- `rect_pio_fill` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x7a08
  **Inferred.** is the CPU fill used when a rectangle is too small for DMA: it holds the two board
  locks with `sleep_lock` and `sleep_unlock` twice each and stores the fill value through BAR2. The
  driver page names it as the shared fallback of the DMA fill at 0x7a08.
- `rect_bigx_fill` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x7b98
  **Inferred.** is the buffered device's fill: five `sleep_lock` and `sleep_unlock` pairs,
  `drv_usectohz` and `itimeout` once, and two calls into the object's own code; request 119 calls it
  on kind 3 at 0x56bc.
- `rad4_rect_dma_move` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x8000
  **Inferred.** moves a rectangle by DMA from the caller's pages or a bounce buffer: it calls
  `userdma`, `maputokv`, `kvtophys`, `dki_dcache_wbinval`, `dki_dcache_wb`, `dki_dcache_inval`,
  `pciio_dmatrans_addr`, `pciio_dmamap_addr`, `pciio_dmamap_done`, `undma`, `unmaputokv` and
  `copyin` and `copyout`, takes the locks with `sleep_lock` nine times and calls five routines in
  the object's own code, the descriptor writer and start sequence by their position. Requests 118
  and 121 call it at 0x5694 and 0x5604.
- `rad4_rect_dma_fill` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x8bf4
  **Established.** is the DMA fill read in full in the rectangle fill and copy section (text 0x8bf4 to
  0x9218): it fills one bounce-buffer row, flushes it with `dki_dcache_wb`, maps it with
  `pciio_dmatrans_addr` or `pciio_dmamap_addr`, and issues one descriptor per row through the
  object's own descriptor helper before each start.
- `rad4_rect_dma_copy` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x9218
  **Established.** is the two-leg board to host to board copy read in full in the rectangle fill and
  copy section (text 0x9218 to 0x99dc); it calls `kvtophys`, `dki_dcache_wb`, `pciio_dmatrans_addr`,
  `sleep_lock` six times and `cmn_err` twice, and stores the plane mask only before the second leg.
- `add_dma_desc` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xa24c
  **Inferred.** appends one 16-byte descriptor at the top of board memory: it builds 0x7ffff0 at
  0xa350 and 0xa354, stores all ones through the mask pointer (block +104) at 0xa338 and the saved
  mask back at 0xa42c, stores the descriptor words through BAR2 at 0xa3c8 and ORs 6 into the next-
  pointer word at 0xa40c, with `sleep_lock` at 0xa30c and 0xa31c around it.
- `rad4_dma_v_move` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x9c74
  **Inferred.** starts DMA channel 0 and waits for it: it calls `sleep_lock` at 0x9cac and 0x9cc0 and
  `ddi_lock` at 0x9cd4, `duart_interrupt_control` four times, clears bit 1 of the `board_control`
  shadow and stores it through block +120 at 0x9d74, builds the mode word 1987 (0x7c3) at 0x9e08,
  arms a timer of 400,000 microseconds with `itimeout` at 0x9e5c, waits with `ddi_sv_wait` at 0x9e94
  and loops a bound of 200 at 0x9ed8.
- `bigx_update` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xa640
  **Inferred.** writes the buffered device's host shadow to the board by DMA: it calls `kvtophys`,
  `dki_dcache_wb`, `pciio_dmatrans_addr`, `pciio_dmamap_addr`, `pciio_dmamap_done` twice and five
  routines in the object's own code under `sleep_lock` three times; request 120 calls it at 0x57dc
  and 0x57fc and `daemon` at 0xa5c4.
- `daemon` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xa47c
  **Inferred.** serves request 128 (case at 0x32e8 calls it at 0x3304): it takes the lock at record
  +2336 with `sleep_lock` at 0xa510 and 0xa594, reads the shadow word at record +136 at 0xa4e4,
  waits an interval with `drv_usectohz` at 0xa54c and `delay` at 0xa55c, and calls `bigx_update` at
  0xa5c4 with the flag 1.

## Keyboard and mouse controller and its serial channels

These routines drive the two-channel UART of the RAD4-KM through the block's +112 pointer; channel A's registers sit at +0x10000 (status), +0x20000 (command) and +0x30000 (data), channel B's at +0x90000, +0xa0000 and +0xb0000 and the interrupt registers at +0x50000, as in [km-controller.md](../../devices/rad4/km-controller.md).
- `init_duart` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xc358
  **Inferred.** resets both channels through the +112 pointer: it stores 0 to the interrupt mask at
  +0x50000 at 0xc380 and 0 to record +140 at 0xc388, then the command bytes 0x1a, 0x20, 0x30, 0x40
  and 0x50 to channel A's command register at +0x20000 (0xc3a0 to 0xc460) and the same to channel
  B's at +0xa0000, then 7 to the mode registers at +0 and +0x80000 (0xc488 to 0xc4b0), and calls
  `write_serial_A`, `write_serial_B`, `read_serial_A` twice and `read_serial_B` twice afterwards.
- `duart_interrupt_control` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xc73c
  **Inferred.** changes the controller's interrupt mask: it takes the interrupt lock with `ddi_lock`
  at 0xc7a8, stores the mask to record +140 (0xc7d8, 0xc7fc) and to the interrupt mask register at
  +0x50000 through the +112 pointer (0xc810 to 0xc818), releases it with `ddi_unlock` at 0xc82c, and
  sets bit 7 of the board-control shadow with 0x80 at 0xc84c or clears it with the mask -129 at
  0xc868, storing the shadow at 0xc888.
- `duart_interrupt` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xc89c
  **Inferred.** services the controller: it reads the interrupt status at +0x50000 (0xc8c4), the
  channel A status at +0x10000 and data at +0x30000 (0xc99c and 0xc9c4) and the channel B status and
  data at +0x90000 and +0xb0000 (0xcb40 and 0xcb68), masks each byte to 0x3ff or 0xff, stores it
  with `sb` at 0xc9f0 and 0xcb94 and sets a flag at record +1212, then signals with `proc_signal`
  using signal 22 at 0xca90 and 0xcc34.
- `write_keyboard` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xcc4c
  **Inferred.** sends a byte to the keyboard: it calls `sleep_lock` and `sleep_unlock` around one call
  to `write_serial_A` or `write_serial_B`, chosen by the channel the keyboard sits on.
- `write_mouse` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xcd04
  **Inferred.** sends a byte to the mouse the same way: `sleep_lock`, then `write_serial_A` or
  `write_serial_B` for the mouse's channel, then `sleep_unlock`.
- `read_serial_A` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xcdbc
  **Established.** polls bit 0 of channel A's status register at +0x10000 (0xcdd8 to 0xcde8) up to
  500,000 times (0x7a120 at 0xcdcc), calling `delay` between polls at 0xce10, then loads the data
  register at +0x30000 (0xce44 to 0xce48); the timeout result is 6 (0xce2c).
- `read_serial_B` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xd1fc
  **Inferred.** is channel B's twin of `read_serial_A`: it has the same size class and calls `delay`,
  and by the register map reads `km_sr_csr_b` and `km_data_b`, which sit 0x80000 above channel A's.
  The body was not read apart from its call.
- `write_serial_A` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xce78
  **Inferred.** sends one byte to channel A: it calls `ddi_lock` once and `ddi_unlock` twice, `delay`
  twice, `drv_usectohz`, `read_serial_A` twice and `cmn_err` once. The calls show a locked wait loop
  around the transmit and a read-back; the transmit register stores were not traced.
- `write_serial_B` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xd2b8
  **Inferred.** is channel B's twin of `write_serial_A` with the same call pattern (`ddi_lock`,
  `ddi_unlock` twice, `delay` twice, `drv_usectohz`, `read_serial_B` twice and `cmn_err`).
- `rad4_open_serial` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xd638
  **Inferred.** opens a keyboard or pointer channel: it calls `sleep_lock` three times and
  `sleep_unlock` seven times, `write_serial_A` and `write_serial_B`, `write_keyboard` and
  `write_mouse` three times each, `read_serial_A` and `read_serial_B` twice each, `proc_ref` twice,
  and `ddi_lock`, `duart_interrupt_control` and `ddi_unlock` once each. The driver page lists the
  bytes it sends (0xff, 0xf0 0x03, 0xf3 0x14, 0xf4).
- `rad4_close_serial` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xda18
  **Inferred.** closes a channel: it takes `sleep_lock` and `ddi_lock` twice, drops the interrupt
  enable with `duart_interrupt_control` twice, sends the disable byte with `write_serial_A` or
  `write_serial_B` (0xf5 for the pointer, per the driver page) and releases the process with
  `proc_unref` twice.
- `rad4_read_serial` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xdc20
  **Established.** copies from the channel's 1,024-byte ring into the caller's iovec until the ring is
  empty or the request is satisfied (read in full for the driver page); it calls nothing and stores
  no register.
- `rad4_write_serial` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xdec4
  **Established.** writes the caller's bytes one at a time through `write_serial_A` or
  `write_serial_B` under `sleep_lock` twice, at most to the end of a 0x4000-byte page per pass (read
  in full for the driver page).
- `rad4_tty_key_init` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xe1c8
  **Established.** sets the key types after `rad4_open_serial`: make-only (0xfd) for codes 0x14, 0x76
  and 0x5f and make and break (0xfc) for 0x12, 0x59, 0x11, 0x58, 0x19 and 0x39, through
  `write_keyboard` nineteen times, ending with 0xf4 (read in full for the driver page).
- `rad4_native_kybd_in` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xe574
  **Inferred.** is 56 bytes with one call, `add_to_keyboard_queue` at 0xe590, and a store to `.sbss`;
  it passes a byte received by the controller to the keyboard queue.
- `rad4_any_kybd_input` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xf45c
  **Inferred.** is 108 bytes with no calls that read two queue words in `.sbss` and return whether the
  keyboard queue holds a byte; `rad4pcipoll` calls it at 0x7070.
- `add_to_keyboard_queue` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xf4c8
  **Inferred.** calls `translate_key` and `pollwakeup`: it converts a received scan code and wakes
  pollers of the keyboard node; the ring store was not traced.
- `add_to_mouse_queue` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xf5a0
  **Inferred.** is 144 bytes with no calls that append one pointer byte to the mouse ring in `.sbss`.
- `key_handler` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xf630
  **Established.** takes bytes from the keyboard ring for the terminal: lock codes 0x8d to 0x8f only
  refresh the LEDs, the four arrow codes 0x94 to 0x97 return ESC and queue a prefix and a final
  letter, and the other special codes produce nothing (read in full for the driver page).
- `translate_key` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xf878
  **Established.** looks a scan code up in the 136-entry set 3 table, applies lock, shift and control
  and the terminal's input flags (read in full for the driver page); it drops codes of 0x88 and
  above.
- `set_kybd_leds` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xfd54
  **Inferred.** sends the lock flags to the keyboard: it calls `write_keyboard` twice and
  `pckm_setleds` once, the first for the PS/2 command 0xed per the driver page, the second for a
  keyboard on the system controller.
- `key_timeout_func` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xfe00
  **Established.** stores 0xff as a byte through its argument at 0xfe14 and returns; it is a timer
  callback that marks an expiry and calls nothing.

## Terminal on the board

The terminal draws 8 by 15 pixel cells into the framebuffer by CPU stores and keeps its state in `.sbss` words at gp-relative offsets -32644 (columns), -32640 (top margin), -32636 (left margin), -32632 (row), -32628 (column), -32624 (pixel y) and -32620 (pixel x), as the cursor routines show. It stores no board register itself; scrolling and erasing go through the DMA copy and fill routines. Overview: [kernel-driver.md](kernel-driver.md#terminal-ttyrdn).
- `rad4_tty_init` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11c20
  **Inferred.** creates the terminal state at open: it calls `tty_screen_init` and `drv_getparm` twice
  and `proc_ref` once, and stores into `.sbss`.
- `rad4_tty_close` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11d44
  **Established.** releases the opener's process reference: its only call is `proc_unref` at 0x11d54
  with the saved process pointer from `.sbss`.
- `tty_screen_init` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xfe28
  **Inferred.** sets the screen geometry: it calls routines in the object's own code twice and stores
  the column and row counts and margins into the terminal words in `.sbss`, from the board's width
  and height; the driver page gives the 80 by 34 cap.
- `rad4_read_tty` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xe5ac
  **Inferred.** is the canonical read with line editing, as the driver page describes: it calls
  `uiomove`, `itimeout` twice, `untimeout` twice, `drv_usectohz` three times, `key_handler` twice,
  `proc_signal` and `delay` and 39 routines in the object's own code; the branches beyond line
  editing were not read.
- `rad4_write_tty` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0xffa0
  **Inferred.** is the terminal output with its escape parser: it calls `uiomove`, `min` and 33
  routines in the object's own code, and passes printable bytes to the screen routine; the table of
  final bytes is described in the driver page.
- `collect_escape_sequence` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1091c
  **Inferred.** gathers the parameters of an escape sequence: it has 456 bytes, no callees and works
  on `.sbss` buffer words; the parameter limit of eight is the driver page's.
- `tty_do_output` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10ae4
  **Inferred.** drives one output byte: it makes 13 calls into the object's own code and reads the
  terminal words in `.sbss`, for the control characters and the printable path.
- `tty_form_feed` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10cd4
  **Inferred.** homes the cursor and clears the screen: it stores 0 to the row and column words
  (0x10ce0, 0x10ce4), the top and left margins to the pixel words (0x10cec, 0x10cf4) and calls the
  screen erase with the argument 2 at 0x10d00.
- `tty_carriage_return` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10d18
  **Established.** stores 0 to the column word at 0x10d24 and the left margin to the pixel x word at
  0x10d2c; it has no calls.
- `tty_line_feed` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10d40
  **Inferred.** moves down a row and scrolls at the bottom: it calls `rad4_rect_dma_copy` and
  `rad4_rect_dma_fill` (a DMA copy of the screen up and a fill of the bottom row) and updates the
  row and pixel words.
- `tty_reverse_line_feed` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10e3c
  **Inferred.** moves up a row and scrolls at the top with `rad4_rect_dma_copy` and
  `rad4_rect_dma_fill`, and updates the row and pixel words.
- `tty_backspace` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10f18
  **Established.** when the column is non-zero (test at 0x10f24) subtracts 1 from the column word
  (0x10f34) and 8 from the pixel x word (0x10f44); it has no calls.
- `tty_destructive_backspace` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x10f58
  **Inferred.** backspaces and erases the cell: it has 268 bytes, no callees and updates the column
  and pixel words and the screen cell.
- `tty_do_char` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11064
  **Inferred.** draws one character cell and is the largest terminal helper at 1544 bytes: it makes
  two calls into the object's own code (the glyph drawing and the cursor), reads the 15-byte glyph
  rows from the table in `.srdata` and advances the column and pixel words.
- `tty_draw_cursor` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1166c
  **Inferred.** draws the block cursor by inverting the 24 colour bits of the cell, as the driver page
  says; it has 356 bytes, no callees and reads the cursor position from `.sbss`.
- `tty_erase_screen` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x117d0
  **Inferred.** clears the screen: it calls `rad4_rect_dma_fill` once and two routines in the object's
  own code.
- `tty_erase_line` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x118e8
  **Inferred.** clears from the cursor to the end of the line with one call to `rad4_rect_dma_fill`.
- `tty_cursor_right` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x119d4
  **Established.** adds the argument to the column word (0x119f0), clamps it to the column count minus
  1 (0x119f8 to 0x11a14) and recomputes the pixel x word as the column times 8 plus the left margin
  (0x11a1c to 0x11a28).
- `tty_cursor_up` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11a3c
  **Established.** subtracts the argument from the row word (0x11a58), clamps it at 0 (0x11a68) and
  recomputes the pixel y word as the row times 15 plus the top margin (0x11a70 to 0x11a80).
- `tty_cursor_down` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11a94
  **Inferred.** is the downward twin of `tty_cursor_up`: 108 bytes, no callees, adds to the row word
  and clamps it to the row count before recomputing the pixel y word.
- `find_tab` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11b00
  **Inferred.** finds the next tab stop from the column word using the tab table in `.srdata`; it has
  288 bytes and no callees.
- `tty_fill_termio` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11d6c
  **Inferred.** copies the terminal's modes into the caller's `termio` block: 244 bytes, no callees,
  reading words from `.sbss` and a table in `.srdata`.
- `tty_fill_termios` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11e60
  **Inferred.** is the same copy for the `termios` layout: 232 bytes, no callees, reading `.sbss`
  words.
- `tty_fill_old_termio` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x11f48
  **Inferred.** is the same copy for the old `termio` layout: 220 bytes, no callees.
- `tty_fill_old_termios` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12024
  **Inferred.** is the same copy for the old `termios` layout: 208 bytes, no callees.
- `tty_set_termio` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x120f4
  **Inferred.** applies a `termio` block to the terminal: it calls `drv_usectohz`, `delay` and `min`
  twice and stores the modes into `.sbss`.
- `tty_set_termios` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12254
  **Inferred.** applies a `termios` block the same way with `drv_usectohz`, `delay` and `min` twice.
- `tty_set_old_termios` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x123a4
  **Inferred.** applies an old `termios` block the same way with `drv_usectohz`, `delay` and `min`
  twice.
- `tty_fill_winsize` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x124dc
  **Inferred.** returns the window size to the caller: 88 bytes, no callees, reading the column and
  row words.
- `tty_flush` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12534
  **Established.** clears the two queue-count words in `.sbss` according to its argument: for 0 or 2
  it stores zero at 0x1255c and for 1 or 2 at 0x12580; it has no calls.
- `tty_get_pgrp` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12594
  **Established.** returns the process group word in `.sbss` (the load at 0x1259c); it has no calls.
- `tty_set_pgrp` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x125b8
  **Established.** stores the word its argument points to into the process group word in `.sbss` at
  0x125cc; it has no calls.
- `tty_get_psid` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x125e0
  **Inferred.** returns the session word in `.sbss`; it is the twin of `tty_get_pgrp` at 36 bytes with
  no calls.
- `tty_set_psid` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12604
  **Inferred.** stores its argument into the session word in `.sbss`; it is the twin of `tty_set_pgrp`
  at 40 bytes with no calls.

## Serial EEPROM

The 93C46 configuration EEPROM is bit-banged through the control register at BAR0 +0x6c (`eeprom_ctl`): the routines build the control word with the clock, chip-select and data bits of the PLX part, which in the constants appear as 0x1000000 (clock), 0x2000000 (select) and 0x8000000 (data in). The record layout is in [modes.md](../../devices/rad4/modes.md#configuration-eeprom-and-startup).
- `seprom_write` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1262c
  **Inferred.** writes bytes of the EEPROM with the 93C46 protocol: it checks the offset and size on
  six `cmn_err` error paths (error 22 at 0x126b4 and others), sends start bits and the write-enable
  command with `send_seprom_bit` three times and `send_seprom_byte` five times, polls readiness with
  `get_seprom_bit` twice and waits with `drv_usectohz` and `delay`; it builds a control word from
  0x2000000 (the `lui` at 0x12880) and stores it at 0x1288c.
- `seprom_read` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12b34
  **Inferred.** reads bytes of the EEPROM: it checks the offset and size on four `cmn_err` paths,
  builds a control word from 0x2000000 (the `lui` at 0x12c2c) and stores it at 0x12c3c, sends the
  read command with `send_seprom_bit` at 0x12c48 and `send_seprom_byte` at 0x12c60 and clocks the
  data back with `get_seprom_bit` twice; it returns 14 on an error at 0x12c94.
- `send_seprom_byte` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12e14
  **Inferred.** sends eight bits most significant first: its loop starts at 7 (0x12e28) and calls
  `send_seprom_bit` once per bit at 0x12e50.
- `send_seprom_bit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12e80
  **Inferred.** clocks one bit out: it stores the control word with the data bit and the clock bit
  0x1000000 (the `lui` at 0x12ebc) through the control register pointer, several times in a row with
  delays of its own loops; it has no calls.
- `get_seprom_bit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x12f60
  **Inferred.** clocks one bit in: it stores the control word with the clock bit 0x1000000 (0x12f80,
  0x12fd4) and reads the data bit back from the same register; it has no calls.

## Early textport table

`rad4_earlyinit` registers these ten routines (nine entries and the compare helper) as the board's hardware textport functions. Until a board attaches they draw into a host buffer that `rad4pciattach` copies to the framebuffer; the board list is the four 24-byte records at the `.srdata` pointer with the board at +0 and an initialised flag at +16. Overview in [kernel-driver.md](kernel-driver.md#early-textport).
- `rad4_earlyinit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1309c
  **Inferred.** registers the board with the textport service once: when the guard word in `.sdata`
  (0x130a4) is zero it allocates 0x800000 bytes (the `lui` at 0x130b4) with `kmem_zalloc` at
  0x130bc, stores the result as `rad4_earlyinit_base`, calls `htp_register_board` at 0x130d8 with
  the width 1280 and the height 1024, sets the guard and returns 1.
- `RAD4BoardTPInit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13044
  **Established.** stores its first argument into the board list at index its second argument (below
  4, test at 0x13058) in 24-byte records at 0x13088; it has no calls.
- `RAD4InitBoard` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13104
  **Inferred.** looks the board up with `RAD4_baseindex` at 0x13114 and stores 1 at record +16
  (0x1313c), marking it initialised.
- `RAD4Reset` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13150
  **Established.** stores 0 at record +16 of the board-list entry its argument names (0x13174),
  clearing the initialised flag; it has no calls.
- `RAD4InitCursor` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13188
  **Established.** is empty: the body only saves its argument and returns, 28 bytes with no calls.
- `RAD4_baseindex` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x131a4
  **Established.** returns the index of the board-list entry whose pointer equals its argument,
  scanning the four 24-byte records (loop bound 4 at 0x131b8, compare at 0x131e4).
- `RAD4TpInit` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13238
  **Inferred.** initialises a board for the textport: it finds the board's list slot with
  `RAD4_baseindex` at 0x13264, calls `RAD4InitBoard` at 0x13298 when its flag is clear and then
  calls the screen routine at 0x132a8 with the flag 0, which is `RAD4TpBlankscreen`.
- `RAD4TpMapcolor` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x132c0
  **Inferred.** stores a colour into the 32-bit colour table in the list's array as `(r << 16) | (g <<
  8) | b` per the driver page; 92 bytes, no calls.
- `RAD4TpColor` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1331c
  **Inferred.** selects the drawing colour by loading the pixel value from the colour table into the
  current-colour word in `.sbss`; 56 bytes, no calls.
- `RAD4TpSboxfi` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13354
  **Inferred.** fills a rectangle with the current pixel value at 32 bits per pixel into the early
  buffer at `rad4_earlyinit_base`, rows counted from the bottom; 540 bytes, no calls.
- `RAD4TpPnt2i` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13570
  **Inferred.** stores one pixel of the current colour into the early buffer at `rad4_earlyinit_base`;
  252 bytes, no calls.
- `RAD4TpDrawbitmap` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x1366c
  **Inferred.** draws a 1-bit glyph in 16-bit rows (bit 15 leftmost) into the early buffer in the
  current colour and advances the current position by the glyph's advances; 612 bytes, no calls.
- `RAD4TpCmov2i` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x138d0
  **Inferred.** sets the current drawing position words in `.sbss` from its two arguments; 52 bytes,
  no calls.
- `RAD4TpBlankscreen` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13904
  **Established.** (The object has no symbol at 0x13904; the name is the inventory's label for this routine.) Stores index 2 to `rgb561_index_lo` and 0 to `rgb561_index_hi` (0x13940, 0x13950),
  reads the data port at block +32 (0x13960), reselects index 2 and writes the value back with bit 0
  cleared by the mask -2 when its flag argument is non-zero (0x1399c) and set with 0x1 when it is
  zero (0x139c0).
- `RAD4TpUnblank` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x139e4
  **Established.** calls `RAD4TpBlankscreen` at 0x139f8 with the flag 0, which sets bit 0 of
  configuration 2 and so turns the RGB outputs on.
- `RAD4TpGetdesc` in `rad4x-1.3k/var/sysgen/boot/rad4pci.o` at 0x13a10
  **Established.** returns 1 when its second argument is 1 (0x13a24) and 0 otherwise; it has no calls.
