# How the repositories fit together

OpenServoCore is split into one repository per board, per crate and per tool. This page shows the path that a request takes from a host program to a servo, the layers of the servo image, the dependencies between the crates and where each kind of test runs.

## From a host program to a servo

1. A host program sends a request. [osc-bus](https://github.com/OpenServoCore/osc-bus), [osc-ident](https://github.com/OpenServoCore/osc-ident) and [osc-bench](https://github.com/OpenServoCore/osc-bench) do this through [osc-client](https://github.com/OpenServoCore/osc-client). [osc-web](https://github.com/OpenServoCore/osc-web) uses [osc-client-web](https://github.com/OpenServoCore/osc-client-web). osc-client-web is the WebUSB build of osc-client and is the npm package `@openservocore/client`. For an identification run, osc-web also uses [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web). osc-ident-web is the npm package `@openservocore/client-ident`.
2. osc-client writes the request to the USB adapter as a record of the OSC adapter protocol. [osc-adapter-protocol](https://github.com/OpenServoCore/osc-adapter-protocol) defines the records. Its [docs/specification.md](https://github.com/OpenServoCore/osc-adapter-protocol/blob/main/docs/specification.md) file specifies the protocol.
3. The adapter is a WCH-LinkE with the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) firmware. The protocol server of [osc-adapter-core](https://github.com/OpenServoCore/osc-adapter-core) turns the record into a command for the bus controller of [osc-bus-controller](https://github.com/OpenServoCore/osc-bus-controller). The bus controller sends the request on the bus as an OSC protocol frame. It keeps to the reply windows and pacing gaps of the protocol. The adapter returns the replies to the host as records. The frames are built with [osc-protocol](https://github.com/OpenServoCore/osc-protocol). osc-protocol also holds the [specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md). A robot's main controller can run osc-bus-controller itself, with no USB link.
4. On the servo, the bus driver of [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) finds the frame in its DMA receive ring. The bus driver gives the request to the dispatcher of [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core).
5. The dispatcher reads or writes the control table. [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) defines the table layout with the derive macros of [control-table](https://github.com/OpenServoCore/control-table). The kernel reads the CONTROL block of the table once in each 2 kHz period. The control loops use the values that the kernel reads.
6. The bus driver sends the reply that the dispatcher builds.

A firmware update takes the same path to the [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader of the servo. The bootloader installs the new image. The adapter uses the tinyboot protocol with servos that wait in their bootloader.

## The layers of a servo image

A servo image is built in [osc-servo-firmware](https://github.com/OpenServoCore/osc-servo-firmware) from the board config of one board revision. From the top down:

| Layer | Repository | What it holds |
|---|---|---|
| Board | osc-servo-firmware | The board config of each board revision (`boards/<board>/<revision>.toml`) with the board's pins, sense chain, protection limits and bus defaults, and the app image and the bootloader image built from it |
| Board config reader | [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec) | Checks the board config and turns it into the firmware's `BoardConfig` at build time |
| Chip | [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32) | The CH32V006 HAL, the providers of the kernel's and drivers' traits, and the runtime with the interrupt handlers |
| Drivers | [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) | The bus driver, the telemetry lane and the status LED, with no chip code |
| Kernel | [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core) | The control loops, estimators, protections and bus services, with no chip code |
| Servo ABI | [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) | The control table, bus rates and identity values |
| Libraries | osc-protocol, control-table, [dma-buffers](https://github.com/OpenServoCore/dma-buffers), [tinymem](https://github.com/OpenServoCore/tinymem) | Frames, the register table, DMA buffers and the mem routines |
| Bootloader | tinyboot | Runs from the chip's system flash and installs new app images over the bus |

The board repositories, such as [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006), hold the hardware only.

## Dependencies between the crates

tinymem, dma-buffers, control-table, osc-protocol and the tinyboot crates (`tinyboot-ch32`, `tinyboot-protocol`) come from crates.io. Each crate in the table below takes its other OpenServoCore dependencies from git, from the `main` branch of each dependency's repository. Where a repository tracks a `Cargo.lock`, that file pins the revisions.

| Crate | Depends on |
|---|---|
| osc-protocol | dma-buffers (optional feature) |
| osc-servo-abi | control-table, osc-protocol |
| osc-servo-core | osc-servo-abi, control-table, osc-protocol |
| osc-servo-drivers | osc-servo-core, osc-servo-abi, control-table, osc-protocol, dma-buffers |
| osc-servo-ch32 | osc-servo-drivers, osc-servo-core, osc-servo-abi, osc-protocol, dma-buffers, tinymem, tinyboot-ch32, osc-board-spec (build) |
| osc-servo-firmware (app, boot) | osc-servo-ch32, tinymem, tinyboot-ch32, osc-board-spec (build) |
| osc-bus-controller | osc-servo-abi, osc-protocol, dma-buffers |
| osc-adapter-protocol | dma-buffers (optional feature) |
| osc-adapter-core | osc-bus-controller, osc-adapter-protocol, osc-servo-abi, osc-protocol, dma-buffers |
| osc-adapter-ch32 | osc-adapter-core, osc-adapter-protocol, osc-bus-controller, osc-servo-abi, osc-protocol, dma-buffers, tinymem |
| osc-integration | osc-servo-core, osc-servo-drivers, osc-servo-abi, osc-protocol, control-table, dma-buffers, osc-bus-controller, osc-adapter-core, osc-adapter-protocol, tinyboot-protocol, osc-board-spec and osc-board-config (build) |
| osc-client | osc-adapter-protocol, osc-servo-abi, osc-protocol, tinyboot-protocol, osc-integration and osc-servo-core (`fake-adapter` feature) |
| osc-client-web | osc-client, osc-ident-config, osc-servo-abi, osc-protocol |
| osc-bus | osc-client, osc-servo-abi, osc-protocol |
| osc-ident | osc-client, osc-ident-config, osc-servo-core, osc-servo-abi, osc-protocol |
| osc-ident-config | osc-servo-abi |
| osc-ident-web | osc-ident, osc-client, osc-servo-abi |
| osc-bench | osc-client, osc-adapter-protocol, osc-servo-core, osc-servo-abi, osc-protocol |

`osc-board-config` is the crate in `boards/` of osc-servo-firmware that holds the board configs. control-table, dma-buffers, tinymem, tinyboot and osc-board-spec depend on no other OpenServoCore crate.

The version of osc-servo-core is the firmware version. osc-servo-abi gives the version of the control table layout as `LAYOUT_MAJOR` and `LAYOUT_MINOR`. The major and minor numbers of osc-servo-core must equal these two values. If they do not, osc-servo-core does not build.

## Where the tests run

- **Unit tests** run in each repository with `cargo test`, on a desktop computer.
- **Simulation.** [osc-integration](https://github.com/OpenServoCore/osc-integration) runs the real bus driver, the real kernel, the bus controller and the adapter's protocol server together on a discrete-event simulator of the bus, with simulated motors. The simulation needs no hardware. osc-client and osc-web use the same simulation for a fake adapter and servo fleet.
- **Hardware.** [osc-bench](https://github.com/OpenServoCore/osc-bench) runs the tests on a bench rig with an adapter and a real servo, and checks the timing on the wire.

[Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) in osc-integration covers all three.
