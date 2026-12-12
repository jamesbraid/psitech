# The X server's board layer, routine by routine

The routines of the standalone X server and its loadable module that send driver requests. Both builds carry the same names; they differ only in addresses, and the module has no fill in `hfbInit`. Everything else in these two files is stock X server code (core requests, GLX, PEX, fonts, transports, the cfb and mfb drawing code) and is out of scope of the inventory because none of it stores a board register. A request number below is the driver's, and its effect is the row of the same number in the [request table](kernel-driver.md#request-handlers-by-address); the argument shapes and call conditions are in [xserver-paths.md](xserver-paths.md#1-where-each-driver-request-is-issued).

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
