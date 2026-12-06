<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenServoCore/.github/main/profile/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/OpenServoCore/.github/main/profile/logo.svg" alt="OpenServoCore logo" width="320">
  </picture>
</p>

OpenServoCore is open hardware and Rust firmware that turn a hobby servo into a smart servo on a bus.

A stock hobby servo such as the SG90 or MG90 takes a PWM pulse and reports nothing back. OpenServoCore replaces the servo's controller board with one that runs its own current, velocity and position loops. The servo reports its position, motor current, voltages and temperature to a host over a three-wire bus (ground, power and data), and many servos share one bus. A USB adapter connects the bus to a computer, and the host tools set up, update and tune the servos.

## Highlights

- Open KiCad boards built around the CH32V006. The CH32V006 is a 48 MHz RISC-V microcontroller. The boards sense the motor current in both directions.
- A bus protocol of its own, the OSC protocol. It uses half-duplex UART on the servo's signal wire at 0.5 to 3 Mbit/s, and the bus is chained from servo to servo.
- A simulation on a desktop computer tests the servo firmware and the adapter together, with no hardware.
- A stock WCH-LinkE debug probe becomes the USB adapter. A command line tool, a browser GUI and an identification tool run on the computer.
- A converted servo takes commands over the bus only. It does not take hobby PWM pulses.

## Getting started

To build a servo and run it from a computer:

1. Build an [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) dev board. JLCPCB assembles it. The builder solders the pin headers and closes one solder jumper by hand. The 50 x 40 mm board is outside the servo and connects to the motor and potentiometer of a gutted hobby servo. It runs on a 1S-2S LiPo or on the 5 V of a WCH-LinkE. The repository holds the Rev. 3A design. The firmware is configured for Rev. 2B today, and Rev. 3A support follows when a Rev. 3A board runs.
2. Build the servo firmware from the osc-dev-v006 repository with nightly Rust. Flash it over a WCH-LinkE with [wlink](https://github.com/ch32-rs/wlink). The osc-dev-v006 README covers the JLCPCB order, the wiring and the first flash.
3. Flash the WCH-LinkE with the adapter firmware from [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32). Wire it to the servo's bus. The WCH-LinkE switches between the stock probe and the adapter over USB, so one WCH-LinkE does both jobs.
4. Find the servo and read its registers with the [osc-bus](https://github.com/OpenServoCore/osc-bus) command line tool, or with the [osc-web](https://github.com/OpenServoCore/osc-web) GUI in a Chromium browser.
5. Measure the servo with [osc-ident](https://github.com/OpenServoCore/osc-ident). osc-ident computes the constants for the servo's control loops and installs them. Until then, the servo runs open loop only.

The [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) swap board goes inside the servo case. Its repository has no firmware yet. The servo firmware runs on the dev board.

Other starting points:

- **Drive servos from a program.** [osc-client](https://github.com/OpenServoCore/osc-client) is the Rust library that the host tools are built on. It runs on the desktop and in the browser.
- **Work on the firmware.** The servo firmware crates are [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core), [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) and [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32). A board repository such as osc-dev-v006 builds its image from them. [osc-integration](https://github.com/OpenServoCore/osc-integration) runs the servo firmware and the adapter's bus code together on a simulated bus with `cargo test`. It needs no hardware.
- **Use a library.** The protocol, the control table, the DMA buffers, the mem routines and the bootloader are separate crates. The Repositories section below lists them. Each README gives its dependency line. Most of the crates are not on crates.io yet. They are used as git dependencies.

## How the pieces fit

**The adapter owns the bus timing.** A host program sends requests to the adapter over USB. The adapter sends the frames on the bus. It keeps to every reply window of the protocol and returns the replies. A program on the computer never times anything on the wire.

**A host sees a servo as a control table.** A host reads and writes the servo's registers by address. The same table definition is compiled into the firmware and the host tools, so both agree on every address. A change lasts until the servo reboots, unless the host saves it.

**The firmware is in layers.** The kernel and the drivers contain no chip code. A chip crate runs them on the CH32V006. A board crate states the board's pins and sense chain in one `board.toml` file. A new board needs a new board crate. A new chip needs a new chip crate.

[How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) shows which crate builds on which.

## Repositories

**Boards** (KiCad)

- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) - the CH32V006 development board, with the servo firmware image and its bootloader.
- [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) - the swap board that fits inside an SG90 or MG90 servo. Its firmware is not in the repository yet.
- [osc-dev-m007](https://github.com/OpenServoCore/osc-dev-m007) - a CH32M007 development board for brushed and BLDC motors. It has no OpenServoCore firmware.

**Servo firmware**

- [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core) - the chip-independent kernel: control loops, estimators, protections and the bus services.
- [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) - the chip-independent bus, telemetry and LED drivers.
- [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32) - the CH32V006 chip layer that runs the kernel and the drivers.
- [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec) - reads a board's board config (`board.toml`), checks it and writes the `BoardConfig` for the firmware build.
- [osc-integration](https://github.com/OpenServoCore/osc-integration) - the simulated servo and adapter, the timing simulation and the integration tests.

**USB adapter**

- [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32) - the adapter firmware for a WCH-LinkE, and the `osc-adapter-link` crate that a client program uses.

**Host tools**

- [osc-bus](https://github.com/OpenServoCore/osc-bus) - command line tool for discovery, ids, bus rates, registers and firmware updates.
- [osc-web](https://github.com/OpenServoCore/osc-web) - web GUI over WebUSB.
- [osc-client](https://github.com/OpenServoCore/osc-client) - Rust library for host programs, with WebUSB bindings.
- [osc-ident](https://github.com/OpenServoCore/osc-ident) - identification, calibration and tuning: measures a servo, computes its constants and installs them.
- [osc-bench](https://github.com/OpenServoCore/osc-bench) - hardware tests and wire measurement tools for a bench rig.

**Protocol and libraries**

Projects outside OpenServoCore can also use these crates.

- [osc-protocol](https://github.com/OpenServoCore/osc-protocol) - the OSC bus protocol: its specification and a `no_std` crate that builds and parses its frames.
- [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) - the servo's control table, bus rates and identity values, with a JSON descriptor of each table layout.
- [control-table](https://github.com/OpenServoCore/control-table) - a `no_std` register table library, built by derive macros.
- [dma-buffers](https://github.com/OpenServoCore/dma-buffers) - ring and queue buffers for DMA transfers on small microcontrollers.
- [tinymem](https://github.com/OpenServoCore/tinymem) - small `memcpy`, `memmove`, `memset` and `memcmp` for small microcontrollers.
- [tinyboot](https://github.com/OpenServoCore/tinyboot) - a bootloader that fits in the 1920-byte system flash of a CH32V003. It updates the servo firmware over the bus.

**Research and history**

- [notebooks](https://github.com/OpenServoCore/notebooks) - the measurements and experiments behind the firmware.
- [open-servo-core](https://github.com/OpenServoCore/open-servo-core) - the original repository, where the project grew. It is archived. The work continues in the repositories above.

## Further reading

- [How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) - the path from a host program to the servo, and the dependencies between the crates.
- [OSC protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md) - the frames, the instructions, the management plane and the timing rules of the bus.
- [Control theory](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/control-theory.md) - the servo's control path, from the sensor front ends to the loops, the estimators and the limits.
- [Servo kernel](https://github.com/OpenServoCore/osc-servo-core/blob/main/docs/osc-servo-kernel.md) - the tick and its phases, the interrupt priorities and the cycle budget.
- [Servo transport](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/osc-servo-transport.md) - the servo's side of the bus, with DMA, framing by the break and the clock discipline.
- [Adapter link](https://github.com/OpenServoCore/osc-host-ch32/blob/main/docs/osc-adapter-link.md) - how a host talks to the adapter over USB.
- [Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) - unit tests, the simulation and the bench tests, and what each one covers.
- [tinyboot handbook](https://openservocore.github.io/tinyboot/) - the bootloader's guide, CLI and porting notes.

## Contributing

Questions and ideas go to [Discussions](https://github.com/orgs/OpenServoCore/discussions). Bug reports and pull requests go to the repository they concern. The Contributing section of each README lists the checks that CI runs on a pull request.

## AI use

I use AI heavily in this project. Claude writes much of the code and drafts most of the documents.

This does not make the project vibe-coded. I review every line before it is merged. The code also has to pass checks, and the checks are the same however the code was written. CI builds and tests every crate. A discrete-event simulation runs the production crates. It caught more than a dozen real bugs before they reached silicon. The turnaround times in the [servo transport](https://github.com/OpenServoCore/osc-servo-drivers/blob/main/docs/osc-servo-transport.md) document were measured on the bench. The project also did not come from one prompt. Its history spans several years and many revisions of the hardware and the firmware.

## License

The firmware, libraries and tools are licensed under either the Apache License, Version 2.0 or the MIT license, at your option. The board designs are licensed under the CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P v2.0). Each repository holds its license files.
