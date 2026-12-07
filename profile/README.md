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

1. Build an [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) dev board. JLCPCB assembles it. The builder solders the pin headers and closes one solder jumper by hand. The 50 x 40 mm board is outside the servo and connects to the motor and potentiometer of a gutted hobby servo. It runs on a 1S-2S LiPo or on the 5 V of a WCH-LinkE. The repository holds the Rev. 3A design. The first firmware release targets Rev. 3A.
2. Get the app and bootloader images of the board's revision from a release zip of [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware), or build them in that repository with nightly Rust. Flash them over a WCH-LinkE with [wlink](https://github.com/ch32-rs/wlink). The osc-dev-v006 README covers the JLCPCB order, the wiring and the first flash.
3. Flash the WCH-LinkE with the adapter firmware from [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32). Wire it to the servo's bus. The WCH-LinkE switches between the stock probe and the adapter over USB, so one WCH-LinkE does both jobs.
4. Find the servo and read its registers with the [osc-bus](https://github.com/OpenServoCore/osc-bus) command line tool, or with the [osc-web](https://github.com/OpenServoCore/osc-web) GUI in a Chromium browser.
5. Measure the servo with [osc-ident](https://github.com/OpenServoCore/osc-ident). osc-ident computes the constants for the servo's control loops and installs them. Until then, the servo runs open loop only.

The [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) swap board goes inside the servo case. osc-servo-firmware has a board config for its Rev. 1A.

Other starting points:

- **Drive servos from a program.** [osc-client](https://github.com/OpenServoCore/osc-client) is the Rust library that the host tools are built on. [osc-client-web](https://github.com/OpenServoCore/osc-client-web) is its build for the browser. A robot's own controller can run the bus itself with [osc-bus-controller](https://github.com/OpenServoCore/osc-bus-controller).
- **Work on the firmware.** The servo firmware crates are [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core), [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) and [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32). [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) builds the images of each board revision from them. [osc-integration](https://github.com/OpenServoCore/osc-integration) runs the servo firmware and the adapter's bus code together on a simulated bus with `cargo test`. It needs no hardware.
- **Use a library.** The protocol, the control table, the DMA buffers, the mem routines and the bootloader are separate crates. The Repositories section below lists them. Each README gives its dependency line. tinymem, dma-buffers, control-table and osc-protocol are on crates.io. The other crates are used as git dependencies.

## How the pieces fit

**The bus controller owns the bus timing.** The host decides what to send. The bus controller runs the wire. It sends the frames, keeps to every reply window of the protocol and returns the replies. On a computer, the bus controller runs in the USB adapter. A host program sends its requests to the adapter over USB. A program on the computer never times anything on the wire. A robot's main controller can run the bus controller itself. It runs one bus controller for each bus.

**A host sees a servo as a control table.** A host reads and writes the servo's registers by address. The same table definition is compiled into the firmware and the host tools, so both agree on every address. A change lasts until the servo reboots, unless the host saves it.

**The firmware is in layers.** The kernel and the drivers contain no chip code. A chip crate runs them on the CH32V006. Each board revision states its pins and sense chain in one board config in osc-servo-firmware. A new board revision needs a new board config. A new chip needs a new chip crate.

[How the repositories fit together](https://github.com/OpenServoCore/.github/blob/main/docs/repositories.md) shows which crate builds on which.

## Repositories

**Boards** (KiCad)

- [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006) - the CH32V006 development board.
- [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) - the swap board that fits inside an SG90 or MG90 servo.
- [osc-dev-m007](https://github.com/OpenServoCore/osc-dev-m007) - a CH32M007 development board for brushed and BLDC motors. It has no OpenServoCore firmware.

**Servo firmware**

- [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) - the board config of each board revision, and the servo image and the bootloader built from it. Its releases hold one zip of images per board revision.
- [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core) - the chip-independent kernel: control loops, estimators, protections and the bus services.
- [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) - the chip-independent bus, telemetry and LED drivers.
- [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32) - the CH32V006 chip layer that runs the kernel and the drivers.
- [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec) - reads a board config, checks it and writes the `BoardConfig` for the firmware build.
- [osc-integration](https://github.com/OpenServoCore/osc-integration) - the simulated servo and adapter, the timing simulation and the integration tests.

**Bus controller and USB adapter**

- [osc-bus-controller](https://github.com/OpenServoCore/osc-bus-controller) - the bus controller. It runs one exchange at a time on a servo bus and keeps every protocol deadline. It has no chip code, so a USB adapter or a robot's own controller can run it.
- [osc-adapter-protocol](https://github.com/OpenServoCore/osc-adapter-protocol) - the OSC adapter protocol: the records that a client exchanges with the USB adapter, and their specification.
- [osc-adapter-core](https://github.com/OpenServoCore/osc-adapter-core) - the chip-independent part of the adapter: the protocol server, the USB pipe and the activity LED.
- [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) - the adapter on the CH32V305: the chip layer and the firmware image for a WCH-LinkE.

**Host tools**

- [osc-bus](https://github.com/OpenServoCore/osc-bus) - command line tool for discovery, ids, bus rates, registers and firmware updates.
- [osc-web](https://github.com/OpenServoCore/osc-web) - web GUI over WebUSB.
- [osc-client](https://github.com/OpenServoCore/osc-client) - Rust library for host programs.
- [osc-client-web](https://github.com/OpenServoCore/osc-client-web) - osc-client in the browser over WebUSB, as the npm package `@openservocore/client`.
- [osc-ident](https://github.com/OpenServoCore/osc-ident) - identification, calibration and tuning: measures a servo, computes its constants and installs them.
- [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web) - the osc-ident identification run in the browser, as the npm package `@openservocore/client-ident`.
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
- [OSC adapter protocol](https://github.com/OpenServoCore/osc-adapter-protocol/blob/main/docs/specification.md) - how a host talks to the adapter over USB.
- [Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) - unit tests, the simulation and the bench tests, and what each one covers.
- [tinyboot handbook](https://openservocore.github.io/tinyboot/) - the bootloader's guide, CLI and porting notes.

## Inspiration

OpenServoCore grew from two earlier open projects.

- [ServoProject](https://github.com/adamb314/ServoProject) by Adam Bäckström gets better control out of a hobby servo with a second encoder, a Kalman filter and system identification. The control design of OpenServoCore builds on it.
- The [Smarter Micro Servo (SMS) Mod](https://hackaday.io/project/176678-smarter-micro-servo-sms-mod) by pat92fr ([source](https://github.com/pat92fr/SMSMod)) puts a controller board inside an MG90S, on a serial bus. The current sensing of OpenServoCore and its ADC sampling timed by center-aligned PWM come from it.

## Contributing

Questions and ideas go to [Discussions](https://github.com/orgs/OpenServoCore/discussions). Bug reports and pull requests go to the repository they concern. The Contributing section of each README lists the checks that CI runs on a pull request.

## AI use

Most of the code and most of the documentation in OpenServoCore are written with AI assistance. AI is a force multiplier, and it has sped up the project tremendously.

As a result of that speed, some code and some docs still have sharp edges in readability. I plan to improve them over time. My priority is to get OpenServoCore into your hands, so that you can use the new capabilities of your servos.

If you'd like to help make any part of the code or the docs easier to read and understand, pull requests are very welcome, written by hand or with AI.

## License

The firmware, libraries and tools are licensed under either the Apache License, Version 2.0 or the MIT license, at your option. The board designs are licensed under the CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P v2.0). Each repository holds its license files.
