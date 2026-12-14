# rad4: the RAD4-KM keyboard and mouse controller

How the kernel driver of release 1.3k drives the keyboard and mouse controller of the RAD4-KM (`12d1:0105`). Ratings are as defined in [README.md](README.md). The register definitions are in [registers.toml](registers.toml) (the `km_` registers); the rest of the driver is in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md).

## Where it is

The controller is in BAR2 of the board, not in a separate region: its register block starts at BAR2 plus 0xe00000, and register `n` of the sixteen is at that base plus `n * 0x10000` (established: the driver builds the pointer in its register block at attach, and every access to the controller goes through it). The earlier notes placed it in a BAR3 and listed 0xe00000 as a pointer with no found use; both are corrected here. The driver accesses it with aligned 32-bit loads and stores and uses only the low eight bits.

## The part

The register layout and every use match the SCN2681/SCC68681 dual UART index for index: mode registers at 0 and 8, status and clock select at 1 and 9, command at 2 and 10, data at 3 and 11, auxiliary control at 4, interrupt status and mask at 5, the output port configuration at 13 and the output-port set and reset at 14 and 15 (established for the use; inferred that the part is that UART or a compatible one, since nothing names it). The status bits the driver tests are receiver ready (bit 0) and transmitter ready (bit 2). The controller is clocked as 0xff in both clock-select registers, the "external clock, 1x" code of the public part, so the PS/2 clock line is inferred to drive the receiver and transmitter clocks.

The counter and timer registers (6, 7, 12 and the start and stop reads at 14 and 15) are unused. Register 12 is the interrupt vector register of the public part, defined for read and write and never touched by this driver. An exhaustive scan of the driver object's register offsets finds no access to 6, 7 or 12 anywhere, not only none in the controller routines (software expectation). Register 4 (auxiliary control) is written once, with 0, which leaves the counter/timer and input-port-change functions of the public part disabled; the output port configuration (13) is written once, with 0. The board's control register has bit 7 set whenever the saved interrupt mask is nonzero (see [registers.toml](registers.toml), `board_control`).

## Initialisation (`init_duart`, established)

Run at attach when the mailbox is zero and the device is `0x105`. In order:

1. Interrupt mask (register 5) written 0; saved mask 0.
2. Both channels: command 0x1a (reset mode pointer, disable receiver and transmitter), 0x20, 0x30, 0x40, 0x50 (reset receiver, reset transmitter, reset errors, reset break change).
3. Both mode registers written 0x07 twice.
4. Auxiliary control 0, both clock selects 0xff, output port configuration 0, output port reset 0xff.
5. Both channels: command 0x05 (enable receiver and transmitter).
6. For each channel, detect the attached device: send 0xff (the PS/2 reset command, see below) and read the reply. A first reply byte of 0xaa followed by 0x00 marks a mouse (code 2); 0xaa followed by anything else marks a keyboard (code 1); no reply leaves the code 0. For a mouse, the channel is then reconfigured: command 0x1a, mode register 0x47, mode register 0x07, command 0x05. The codes are stored in the board state; in the same order the driver treats channel A first, channel B second.

When the mailbox is nonzero the driver does not run this: it takes the codes from mailbox words 1 and 2 instead (BAR0 offsets 0x44 and 0x48), which means a firmware initialiser that ran first stored them there (established).

## Transmit and receive

- **Transmit** (`write_serial_A`, `write_serial_B`): wait up to 5000 polls for transmitter ready, set output port bit 2 (channel A) or 3 (channel B), write the byte, pause 60 ms, then with the interrupt lock held reset the transmitter (command 0x20), mask the channel's interrupt, enable the transmitter (command 0x01), and toggle output bits 6 and 2 (or 7 and 3) in a set-and-reset sequence with short busy delays. It then reads a byte and expects the byte it sent, followed by 0xfa (the PS/2 acknowledge) or 0xf4, and retries up to five times, logging an error when all fail (established). Which of the two physical channels carries the keyboard is not fixed: `write_keyboard` and `write_mouse` take a lock and dispatch on a per-channel role byte (1 keyboard, 2 pointer) set by the detection above, so each routes to whichever channel holds that role. Channel B's role byte, waiter flag and waiting-process ID live in a separate region of the driver's board structure, not at channel A's offsets plus a fixed stride, so the register addressing's index-plus-8 pattern does not extend to driver state (software expectation). The role of the output port bits is inferred: they gate the PS/2 clock and data lines open-collector style so the controller can send a byte to the device, which the plain UART transmitter cannot do for a clocked protocol.
- **Receive** (`read_serial_A`, `read_serial_B`): wait up to 500,000 polls for receiver ready and return the byte, or 6 on timeout.
- **Interrupt** (`duart_interrupt`): reads the interrupt status and ANDs it with the saved mask; bit 1 drains channel A's receive FIFO and bit 5 channel B's into a 1,024-byte ring buffer per device (the ring's capacity is one less than its size), then signals the reading process. The driver assigns the ring by what the channel carries: keyboard bytes go to the keyboard ring and mouse bytes to the pointer ring, whichever channel they came in on (established).
- **Where bytes are translated.** `duart_interrupt` stores each received data byte untranslated in the role's ring for both channels. The translating path is `add_to_keyboard_queue`, which calls `translate_key` and drops a byte when it returns 0xff, and is reached only from `rad4_native_kybd_in`; no caller of that routine resolves inside the driver object. It may be a callback registered for another input source, so whether keyboard bytes from this controller are ever translated in the driver, as against by the terminal's `key_handler` on reading the ring, is unknown (software expectation for what was read). `add_to_mouse_queue` queues its byte with no translation.
- **Enable and disable** (`duart_interrupt_control`): per device, set or clear the channel's mask bit (2 for A, 0x20 for B) in the saved mask, write it to register 5, and set or clear board-control bit 7 accordingly. DMA and mode programming drop both enables for their duration (established, see the kernel driver page).

Everything above the receive ring is read in [the kernel driver page](../../software/rad4/kernel-driver.md#keyboard-pointer-and-escape-sequences): the keyboard is put in PS/2 scan code set 3 with per-key types, the terminal's `translate_key` and `key_handler` turn set 3 codes into characters and arrow-key escape sequences, the LEDs are driven with the PS/2 `0xed` command, and the `/dev/rad4_kbd` and `/dev/rad4_pntr` reads copy from the 1,024-byte rings (established). The pointer is put in streaming mode with a sample rate of 20 (`0xf3 0x14`, `0xf4`); how the pointer's packets are decoded by the readers of `/dev/rad4_pntr` (the server's input code and `rad4_X_knp`) was not read here.

## Board-level interrupt gate

`duart_interrupt_control` takes a role (1 or 2), not a channel number: it finds the channel that currently holds that role, computes that channel's bit in the interrupt registers (0x02 for A, 0x20 for B), updates the saved mask (a shadow at offset 0x8c of the board structure, written to register 5 in the same critical section under the driver's interrupt lock), then sets or clears bit 0x80 of a second byte (shadow at offset 0x88) according to whether the saved mask is nonzero and stores it through a second register pointer at offset 0x78, a sibling of the controller's register-base pointer at 0x70. Software expectation. That second pointer is inferred to be the board control register (bit 7, see [registers.md](registers.md#register-board_control)), so the controller's aggregate interrupt output has a board-level gate above the chip's own mask; which silicon sits behind that register is not named anywhere in the object (unknown).

## What the controller part and the wiring are not

- The 64 KiB spacing of the sixteen registers is the board's own address decode, not the public part's register-select spacing, which is a few address bits wide on every member of the family (inferred).
- Bit 6 of mode register 1 differs between the universal setup (0x07) and the pointer setup (0x47). The public part documents that bit as the receive-interrupt source select (receiver ready against FIFO full), which would suit a pointer's multi-byte packets; this reading was not checked against a cited data-sheet page (inferred).
- The PS/2 command and reply bytes travel in the part's own asynchronous framing, with no bit-banged or 8042-style parallel logic anywhere in the driver object, so no connector or bridge-chip evidence exists (software expectation).
- No PCI configuration capture, board photograph, ROM image or traced boot exists for a `12d1:0105` function. Whether its configuration space and BAR layout match the RAD4's (`12d1:0104`) is unknown; the driver treats the two alike except for the controller block, which is software expectation only. Would be settled by a configuration-space read of a RAD4-KM.

## What the owner's guide says about the RAD4-KM

Owner's Guide, software revision 1.3, 15 November 1997 (established for what it says; nothing independent confirms the silicon).

- The guide presents the RAD4 and the RAD4-KM as one product line ("RAD4 Graphics Head"), describing the 8 MB frame buffer and 200 MHz RAMDAC once for both identities. That the KM board's frame buffer, memory and RAMDAC are the same parts as the `12d1:0104` board's is inferred from that presentation only.
- Roles: on an Origin 200 the RAD4 is the primary display; on an Origin 2000, which has no native keyboard and mouse port, the RAD4-KM is. On an O2 or Octane the RAD4-KM is the standalone-server board when the keyboard and mouse must come from the card, selected by turning the `rad4X_merged_server` and `rad4X_second_server` chkconfig flags off. Additional heads on an Origin 200 or 2000 are a RAD4 for more screens or a RAD4-KM for more users. The guide's release-1.3 change list says the number of RAD4 boards in a system rose to 16 (the shipped 1.3k driver refuses a fifth board; see [README.md](README.md#supported-systems-and-releases)).
- Connectors: the Origin 2000 installation step says to connect the keyboard and mouse (the SGI mouse preferred) to "either connector" on the RAD4-KM, so there are at least two, each taking either device. The guide names no connector type for them. Its phrase "round connector" belongs to the separate Origin 200 sequence and describes that chassis's native ports, not the card's (an earlier note had it wrong). The later RAD4C-KM sheet's 9-pin DIN connectors belong to a different product ([behaviour.md](behaviour.md#rad4c-km)).
- Startup resolves the device names by walking the kernel hardware graph for vertices named `rad4_kbd` and `rad4_pntr` (with `.N` forms for further boards) and linking them under `/dev`; the standalone X server then takes `-kybd /dev/rad4_kbd -pntr /dev/rad4_pntr` for a KM board, against `/dev/input/keyboard` and `/dev/input/mouse` for native ports ([xserver-paths.md](../../software/rad4/xserver-paths.md)). That one driver binary serves both identities is inferred: the guide says only that the install procedure, the master file and the vertex naming are the same for both.

## PS/2 correspondence (inferred)

The command 0xff is the PS/2 "reset" command, 0xaa the self-test pass reply and 0xfa the acknowledge; 0xf4 is the PS/2 "enable data reporting" command, so the driver evidently accepts its echo as well as the acknowledge; an 0xaa reply followed by a device ID of 0x00 is a PS/2 mouse. The driver's detection logic matches that and the connector is described by the owner's guide as keyboard and mouse ports. The RAD4C-KM product sheet's two 9-pin DIN connectors are a different, later board.

## Not known

The controller part number, the board wiring of its output port bits, the interrupt routing from the UART to the PLX local interrupt input (the board-control register's bit 7 is the only board-level control the driver touches) and whether the RAD4-KM has a separate crystal. Unknown: no shipped software or published source depends on them. Routes tried: the whole controller path in the driver, including the terminal's keyboard and pointer paths; the option ROM's keyboard read (it polls bit 4 of the board-control register, which no driver path reads); the SCC68681 data sheet and the product sheet.

## Review note

Independent review, 2026-11-21 (not the author). The keyboard and pointer paths this page points to are reviewed in [../../software/rad4/kernel-driver.md](../../software/rad4/kernel-driver.md); the UART register layout and the unknowns were not re-read.
