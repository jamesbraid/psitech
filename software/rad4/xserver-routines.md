# The X server's board layer, routine by routine

The routines of the standalone X server and its loadable module that send driver requests, followed by the standalone server's screen, input and drawing glue, whose call lists were resolved through its import table; the module's copy of that glue has not been read. Both builds carry the same names; they differ only in addresses, and the module has no fill in `hfbInit`. Everything else in these two files is stock X server code (core requests, GLX, PEX, fonts, transports, the cfb and mfb drawing code) and is out of scope of the inventory because none of it stores a board register. A request number below is the driver's, and its effect is the row of the same number in the [request table](kernel-driver.md#request-handlers-by-address); the argument shapes and call conditions are in [xserver-paths.md](xserver-paths.md#1-where-each-driver-request-is-issued).

Each entry names the address of the instruction that loads the request number into the argument register; the call itself is a jump-and-link through the ioctl stub within the next few instructions (the load sometimes sits in the delay slot of that jump). The request numbers and addresses were read from the listing of each build; the argument shapes come from the earlier call-site reading and were not re-read.

## Standalone server

- `hfbInit` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x488e00
  **Inferred.** sends request 113 (GETTIMING) with the `addiu` at 0x488ec8 to read the width, height
  and refresh label, and request 119 (RECT_FILL) at 0x488f20 to clear the whole screen with the mask
  all ones and the value 0; the fill is sent once per screen at start-up by the standalone server
  and not by the module. The cases are in the request table of the driver page.
- `rad4_probe` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a218
  **Inferred.** sends request 113 (GETTIMING) at 0x48a264, the same read of width, height and label as
  `hfbInit`; no caller was found for it in the object.
- `rad4_move_cursor` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x489014
  **Inferred.** sends request 115 (SETCURSOR_POS) at 0x489064 with the pointer's x and y, which the
  driver stores as the RAMDAC cursor location; it is called from `move_cursor` when the pointer
  device is the native kind.
- `hfbwarp_cursor` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a2cc
  **Inferred.** sends request 115 (SETCURSOR_POS) at 0x48a31c to place the cursor at a requested
  position; no caller was found for it in the object.
- `rad4_cursor_onoff` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4890a0
  **Inferred.** sends request 122 (SETCURSOR_ON) at 0x4890e0 or request 123 (SETCURSOR_OFF) at
  0x489120 according to its flag; the driver writes 0x21 or 0 to RAMDAC cursor control (index 0x30).
  `cross_screen` calls it when the pointer enters or leaves a screen.
- `hfbset_cursor` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a36c
  **Inferred.** sends request 117 (SETCURSOR_MAP) at 0x48a510 with the hot spot and the two 64 by 64
  one-bit planes, and then request 116 (SETCURSOR_CLUT) at 0x48a56c with the six cursor colours; the
  order matches the driver's use of the pixel map before the colour table.
- `rad4_putrect` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x489f4c
  **Inferred.** sends request 118 (RECT_WRITE) at 0x48a17c: it fills the rectangle record with mask
  0x00ffffff, or 0x0f000000 with the data shifted into the overlay nibble for an overlay-visual
  window, and the driver writes the pixels by DMA or CPU.
- `rad4_getrect` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x489d54
  **Inferred.** sends request 121 (RECT_READ) at 0x489e18 and 0x489f10, the second for the overlay
  path; the mask is 0xf0ffffff, or 0x0f000000 for an overlay window, and the overlay data is shifted
  down by 24 bits on return.
- `rad4_setmask` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a1bc
  **Inferred.** sends request 120 (SET_MASK) at 0x48a1ec with the plane mask as the value in the
  argument slot; `cfb32ValidateGC` calls it, and the driver stores the value to the mask register if
  it differs from the saved one.
- `paint_win_type` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48aeac
  **Inferred.** sends request 119 (RECT_FILL) at 0x48b014 with the mask 0xf0000000 and the window type
  shifted left 28 as the value, which paints the window-type nibble of a window's pixels.
- `repaint_win_type` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48be60
  **Inferred.** sends request 119 (RECT_FILL) at 0x48c05c with the window-type mask 0xf0000000,
  repainting the type nibble over the boxes of a region.
- `rad4_ValidateVisual` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48e790
  **Inferred.** sends request 119 (RECT_FILL) at 0x48ebf4 with mask 0x0f000000 and value 0 over each
  box of a newly validated region, which clears the overlay nibble.
- `init_ramdac` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48c550
  **Inferred.** sends request 120 (SET_MASK) at 0x48c5c4 with the value 0x0fffffff (built at 0x48c5b4)
  and request 124 (SCREEN_ON) at 0x48c5d0; before them a 16-step loop calls the driver once per
  window attribute table entry for requests 103 to 112, with the call at 0x48c594.
- `g1TellGainedMap` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48d578
  **Inferred.** sends request 134 (SET_OVERLAY_START) at 0x48d64c with the overlay colormap's LUT
  start; the driver rewrites all 256 overlay window attribute entries with `((arg & 0xf) << 6) |
  0x31`.
- `save_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4886e4
  **Inferred.** sends request 125 (SCREEN_OFF) at 0x488760 and request 124 (SCREEN_ON) at 0x48877c,
  which clear and set bit 0 of RAMDAC configuration 2 and so blank and unblank the screen for the
  screen saver.

## Loadable module

- `hfbInit` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaa380
  **Inferred.** sends request 113 (GETTIMING) with the `addiu` at 0x3fcaa478 to read the width, height
  and refresh label of the screen it starts; the module sends no fill here, the standalone server's
  copy does. The case is in the request table of the driver page.
- `rad4_probe` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcab338
  **Inferred.** sends request 113 (GETTIMING) at 0x3fcab390, the same read of width, height and label
  as `hfbInit`; no caller was found for it in the object.
- `rad4_move_cursor` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaa590
  **Inferred.** sends request 115 (SETCURSOR_POS) at 0x3fcaa5f0 with the pointer's x and y, which the
  driver stores as the RAMDAC cursor location; it is called from `move_cursor` when the pointer
  device is the native kind.
- `hfbwarp_cursor` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcab404
  **Inferred.** sends request 115 (SETCURSOR_POS) at 0x3fcab464 to place the cursor at a requested
  position; no caller was found for it in the object.
- `rad4_cursor_onoff` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaa64c
  **Inferred.** sends request 122 (SETCURSOR_ON) at 0x3fcaa6a4 or request 123 (SETCURSOR_OFF) at
  0x3fcaa6f8 according to its flag; the driver writes 0x21 or 0 to RAMDAC cursor control (index
  0x30). `cross_screen` calls it when the pointer enters or leaves a screen.
- `hfbset_cursor` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcab4ec
  **Inferred.** sends request 117 (SETCURSOR_MAP) at 0x3fcab778 with the hot spot and the two 64 by 64
  one-bit planes, and then request 116 (SETCURSOR_CLUT) at 0x3fcab86c with the six cursor colours;
  the order matches the driver's use of the pixel map before the colour table.
- `rad4_putrect` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcab0a0
  **Inferred.** sends request 118 (RECT_WRITE) at 0x3fcab278: it fills the rectangle record with mask
  0x00ffffff, or 0x0f000000 with the data shifted into the overlay nibble for an overlay-visual
  window, and the driver writes the pixels by DMA or CPU.
- `rad4_getrect` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaaeb8
  **Inferred.** sends request 121 (RECT_READ) at 0x3fcaafac and 0x3fcab058, the second for the overlay
  path; the mask is 0xf0ffffff, or 0x0f000000 for an overlay window, and the overlay data is shifted
  down by 24 bits on return.
- `rad4_setmask` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcab2c0
  **Inferred.** sends request 120 (SET_MASK) at 0x3fcab310 with the plane mask as the value in the
  argument slot; `cfb32ValidateGC` calls it, and the driver stores the value to the mask register if
  it differs from the saved one.
- `paint_win_type` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaf5d0
  **Inferred.** sends request 119 (RECT_FILL) at 0x3fcaf79c with the mask 0xf0000000 and the window
  type shifted left 28 as the value, which paints the window-type nibble of a window's pixels.
- `repaint_win_type` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcb019c
  **Inferred.** sends request 119 (RECT_FILL) at 0x3fcb0514 with the window-type mask 0xf0000000,
  repainting the type nibble over the boxes of a region.
- `init_ramdac` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcb0c30
  **Inferred.** sends request 120 (SET_MASK) at 0x3fcb0cb0 and request 124 (SCREEN_ON) at 0x3fcb0cc8,
  the start-up mask and the screen enable.
- `save_screen` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcade48
  **Inferred.** sends request 125 (SCREEN_OFF) at 0x3fcaded0 and request 124 (SCREEN_ON) at
  0x3fcadef0, which clear and set bit 0 of RAMDAC configuration 2 and so blank and unblank the
  screen for the screen saver.
- `install_bt463` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcb216c
  **Inferred.** sends request 102 (SETLUTSS) at 0x3fcb22e4 with a start of 0 and a count of 1024
  packed colours after the colormap has been generated by `generate_palette`; the driver loads them
  in the next frame.
- `paint_solid` in `rad4x-1.3k/usr/lib/X11/dyDDX/psitech.so` at 0x3fcaf7e8
  **Inferred.** sends request 119 (RECT_FILL) at 0x3fcaf90c to fill a window with a solid colour under
  the mask 0x00ffffff, or 0x0f000000 for an overlay window.

## Screen, input and drawing glue in the standalone server

These routines send no request themselves. Their call lists were resolved through the server's import table; the roles are read from the calls and, for the empty routines, from the instructions.

- `AbortDDX` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x486560
  **Established.** is empty: it is 8 bytes, a `jr ra` at 0x486560 and a no-op, so the server's abort
  path sends no request and stores no register.
- `ddxGiveUp` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x487e90
  **Established.** is empty in the same way: 8 bytes, a `jr ra` at 0x487e90 and a no-op, so shutting
  the server down sends no request and stores no register.
- `InitInput` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x486e4c
  **Inferred.** sets up the input side of the server: it calls `AddInputDevice` twice,
  `RegisterKeyboardDevice`, `RegisterPointerDevice` and `miRegisterPointerDevice`, `mieqInit`,
  `SetInputCheck`, `BSDsignal` (the SIGIO handler), `RegisterBlockAndWakeupHandlers`, `MakeAtom`,
  `ChangeWindowProperty` and `miPointerAbsoluteCursor`. It sends no driver request itself.
- `InitOutput` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x487218
  **Inferred.** creates the screens: it calls `AddScreen` and `FatalError` (the failure path) and
  nothing else, so the per-screen work is in the initialiser it hands to `AddScreen`.
- `ProcessInputEvents` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48738c
  **Inferred.** drains the input queue: it calls `mieqProcessInputEvents` and `miPointerUpdate` and
  nothing else in its 92 bytes.
- `ddxProcessArgument` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x487e98
  **Inferred.** parses the server's own command-line options with `strcmp` fifteen times and `atoi`
  seven times; it sends no request.
- `ddxUseMsg` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x488204
  **Inferred.** prints the option help with `ErrorF` nine times; it sends no request.
- `init_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4882e0
  **Inferred.** initialises one screen: it calls `malloc`, `hfbInit` (which reads the mode and clears
  the screen), `init_ramdac` (mask and screen on), `cfb32ScreenInit` twice,
  `AllocateScreenPrivateIndex`, `miPointerInitialize` and `cfbCreateDefColormap`, and logs six
  messages with `ErrorF`.
- `close_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x488680
  **Inferred.** closes the screen: its only call is `close`, on the board device's descriptor, in 100
  bytes.
- `flush_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4887cc
  **Inferred.** calls `BSDsignal`, `alarm` and `install_colormap`: its call list shows a timer signal
  arming a colormap install; what it flushes beyond that was not read.
- `move_cursor` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4889a8
  **Inferred.** calls `rad4_move_cursor` and nothing else in 52 bytes, which is how a pointer move
  reaches the driver's cursor position request.
- `cursor_off_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4889dc
  **Established.** moves the pointer between neighbouring screens without a call: it compares the
  screen index with the screen count at +68 of the screen table, picks the next or previous screen
  entry at +76 or +68 and adds or subtracts the screen's width (halfword at +8) to the x coordinate
  (0x488a28 to 0x488a74).
- `cross_screen` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x488a80
  **Inferred.** calls `rad4_cursor_onoff` and nothing else in 52 bytes, which is the cursor on or off
  request when the pointer crosses to another screen, per the call-site page.
- `hfbconstrain_cursor` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a358
  **Established.** is empty: it stores its three arguments to the stack at 0x48a358 to 0x48a360 and
  returns at 0x48a364, so no pointer constraint is applied.
- `rad4_getline` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x489164
  **Inferred.** reads a scanline by calling `rad4_getrect` three times; it is a wrapper of 1512 bytes
  whose branches were not traced.
- `rad4_putline` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48974c
  **Inferred.** writes a scanline by calling `rad4_putrect` three times and `ErrorF` three times; it
  is a wrapper of 1544 bytes whose branches were not traced.
- `rad4PostKbdEvent` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48a650
  **Inferred.** turns a key from the board into X events: it calls `LookupKeyboardDevice`,
  `GetTimeInMillis` and `mieqEnqueue` four times.
- `rad4PaintWindow` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48aa80
  **Inferred.** paints a window background and calls `paint_win_type` once, after reading a screen-
  private pointer from the global table; it sends no request itself.
- `rad4ClearToBackground` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48ab04
  **Inferred.** clears a window area to its background through three reads of the screen-private
  pointer in the global table and no call, in 608 bytes.
- `rad4GetSpans` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48c0f0
  **Inferred.** reads scanline spans from the screen: it calls `rad4_getline`, `mfbGetSpans`,
  `cfb32GetSpans` and `FatalError`, choosing the reader by the drawable's depth.
- `generate_palette` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48c7b8
  **Inferred.** builds the colour palette for a colormap and calls only `ErrorF` in 2832 bytes;
  `install_colormap` calls it twice before the request 102 is sent.
- `g1TellLostMap` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48d498
  **Inferred.** handles a colormap being uninstalled: it calls `FindWindowWithOptional`,
  `LookupIDByType`, `repaint_win_type` and `TellLostMap`, repainting the window types of the
  affected windows.
- `install_colormap` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48d984
  **Inferred.** installs a colormap: it calls `generate_palette` twice, `WalkTree` four times and
  `next_window_type`, and reads the screen-private pointer in the global table twice.
- `rad4CopyWindow` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48e2f0
  **Inferred.** copies a window's contents without any call in 276 bytes; it reads the screen-private
  pointer in the global table twice.
- `rad4KbdGetMapping` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x48edc0
  **Inferred.** returns the keyboard mapping in 444 bytes without any call.
- `cfb32ValidateGC` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x4aaaa8
  **Inferred.** validates a graphics context for 32-bit drawing: it calls `rad4_setmask` twice, which
  sets the plane mask by request 120, and the stock `cfb32CopyPixmap`, `cfb32PadPixmap`,
  `cfb32CopyRotatePixmap`, `cfb32ReduceRasterOp`, `cfb32MatchCommon`, `miComputeCompositeClip`,
  `miCreateGCOps` and `miDestroyGCOps`.
- `rad4InitVisuals` in `rad4x-1.3k/var/rad4/Xradsgi` at 0x783840
  **Inferred.** builds the screen's visual list: it calls `Xalloc` three times, `memcpy` twice,
  `ErrorF` and `FakeClientID`.

## Command-line tools

The tools' `main` routines and `rad4setres`'s two helpers send these requests, found the same way (the request number is loaded within a few instructions of the call).

- `usage` in `rad4x-1.3k/usr/bin/rad4setres` at 0x10000e00
  **Inferred.** Sends request 135 (GETTIMING_EX) at 0x10000f64 and 0x10000fa8, which makes the driver return a mode record's width, height and label; the routine therefore lists the available modes to the user. That it prints them is from the request and its position in the routine, not from a read of the string output.
- `set_gamma` in `rad4x-1.3k/usr/bin/rad4setres` at 0x10001080
  **Inferred.** Sends request 127 (SET_GAMMA_LUT) at 0x10001134, which writes 256 entries to each of the three gamma tables of the RAMDAC; it is the routine behind the `-gamma` option, per the driver page.
- `main` in `rad4x-1.3k/usr/bin/rad4setres` at 0x10001180
  **Inferred.** Sends request 126 (SET_PCI_READ_COMMAND) at 0x1000128c and request 114 (SETTIMING) at 0x100012c4, the bus read command nibble and a new mode; these are the `-rcmd` and resolution options of the tool.
- `main` in `rad4x-1.3k/var/rad4/rad4d` at 0x10000b58
  **Established.** Sends request 128 (DAEMON) with the `addiu` at 0x10000ba4 in a loop; the daemon passes the value 2 and repeats while the result is not negative, as the driver page records.
- `main` in `rad4x-1.3k/var/rad4/rad4_prog` at 0x10000dc8
  **Inferred.** Sends request 129 at 0x100014c8, 130 at 0x1000156c, 131 at 0x1000137c and 132 at 0x10001404, the flash sector write and read and the serial EEPROM write and read; it is the programming tool of the package.
