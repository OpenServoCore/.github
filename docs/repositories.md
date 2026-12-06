# How the repositories fit together

OpenServoCore is split into one repository per board, per crate and per tool. This page shows the path that a request takes from a host program to a servo, the layers of the servo image, the dependencies between the crates and where each kind of test runs.

## From a host program to a servo

1. A host program sends a request. [osc-bus](https://github.com/OpenServoCore/osc-bus), [osc-ident](https://github.com/OpenServoCore/osc-ident) and [osc-bench](https://github.com/OpenServoCore/osc-bench) do this through [osc-client](https://github.com/OpenServoCore/osc-client). [osc-web](https://github.com/OpenServoCore/osc-web) uses the WebUSB build of osc-client. That build is the npm package `@openservocore/client`.
2. osc-client writes the request to the USB adapter as a record of the adapter link. The `osc-adapter-link` crate of [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32) defines the records. The [docs/osc-adapter-link.md](https://github.com/OpenServoCore/osc-host-ch32/blob/main/docs/osc-adapter-link.md) file of the same repository specifies the link.
3. The adapter firmware (osc-host-ch32, on a WCH-LinkE) sends the request on the bus as an OSC protocol frame. It keeps to the reply windows and pacing gaps of the protocol. It returns the replies to the host as records. The adapter builds the frames with [osc-protocol](https://github.com/OpenServoCore/osc-protocol). osc-protocol also holds the [specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md).
4. On the servo, the bus driver of [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) finds the frame in its DMA receive ring. The bus driver gives the request to the dispatcher of [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core).
5. The dispatcher reads or writes the control table. [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) defines the table layout with the derive macros of [control-table](https://github.com/OpenServoCore/control-table). The kernel reads the CONTROL block of the table once in each 2 kHz period. The control loops use the values that the kernel reads.
6. The bus driver sends the reply that the dispatcher builds.

A firmware update takes the same path to the [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader of the servo. The bootloader installs the new image. The adapter uses the tinyboot protocol with servos that wait in their bootloader.

## The layers of a servo image

A servo image is built in the board's repository, for example in the `firmware/` folder of [osc-dev-v006](https://github.com/OpenServoCore/osc-dev-v006). From the top down:

| Layer | Repository | What it holds |
|---|---|---|
| Board | osc-dev-v006 `firmware/` | The board config, `board.toml`, with the board's pins, sense chain, protection limits and bus defaults, the app image and the bootloader image |
| Board config reader | [osc-board-spec](https://github.com/OpenServoCore/osc-board-spec) | Checks the board config and turns it into the firmware's `BoardConfig` at build time |
| Chip | [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32) | The CH32V006 HAL, the providers of the kernel's and drivers' traits, and the runtime with the interrupt handlers |
| Drivers | [osc-servo-drivers](https://github.com/OpenServoCore/osc-servo-drivers) | The bus driver, the telemetry lane and the status LED, with no chip code |
| Kernel | [osc-servo-core](https://github.com/OpenServoCore/osc-servo-core) | The control loops, estimators, protections and bus services, with no chip code |
| Servo ABI | [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi) | The control table, bus rates and identity values |
| Libraries | osc-protocol, control-table, [dma-buffers](https://github.com/OpenServoCore/dma-buffers), [tinymem](https://github.com/OpenServoCore/tinymem) | Frames, the register table, DMA buffers and the mem routines |
| Bootloader | tinyboot | Runs from the chip's system flash and installs new app images over the bus |

## Dependencies between the crates

Each crate in the table below takes its OpenServoCore dependencies from git, from the `main` branch of each dependency's repository. `tinyboot-ch32` is the one exception. It is the CH32 crate of tinyboot. It comes from crates.io. Where a repository tracks a `Cargo.lock`, that file pins the revisions.

| Crate | Depends on |
|---|---|
| osc-protocol | dma-buffers (optional feature) |
| osc-servo-abi | control-table, osc-protocol |
| osc-servo-core | osc-servo-abi, control-table, osc-protocol |
| osc-servo-drivers | osc-servo-core, osc-servo-abi, control-table, osc-protocol, dma-buffers |
| osc-servo-ch32 | osc-servo-drivers, osc-servo-core, osc-servo-abi, osc-protocol, dma-buffers, tinymem |
| osc-dev-v006 firmware | osc-servo-ch32, tinymem, tinyboot-ch32 (crates.io), osc-board-spec (build) |
| osc-host-ch32 | osc-protocol, osc-servo-abi, dma-buffers, tinymem |
| osc-integration | osc-servo-core, osc-servo-drivers, osc-servo-abi, osc-protocol, control-table, dma-buffers, osc-board-spec, osc-host-ch32 |
| osc-client | osc-host-ch32, osc-servo-core, osc-servo-abi, osc-protocol, osc-integration |
| osc-bus | osc-client, osc-servo-abi, osc-protocol |
| osc-ident | osc-client, osc-servo-core, osc-servo-abi, osc-protocol |
| osc-bench | osc-client, osc-host-ch32, osc-servo-core, osc-servo-abi, osc-protocol |

control-table, dma-buffers, tinymem, tinyboot and osc-board-spec depend on no other OpenServoCore crate.

The version of osc-servo-core is the firmware version. osc-servo-abi gives the version of the control table layout as `LAYOUT_MAJOR` and `LAYOUT_MINOR`. The major and minor numbers of osc-servo-core must equal these two values. If they do not, osc-servo-core does not build.

## Where the tests run

- **Unit tests** run in each repository with `cargo test`, on a desktop computer.
- **Simulation.** [osc-integration](https://github.com/OpenServoCore/osc-integration) runs the real bus driver, the real kernel and the adapter's bus engine together on a discrete-event simulator of the bus, with simulated motors. The simulation needs no hardware. osc-client and osc-web use the same simulation for a fake adapter and servo fleet.
- **Hardware.** [osc-bench](https://github.com/OpenServoCore/osc-bench) runs the tests on a bench rig with an adapter and a real servo, and checks the timing on the wire.

[Testing](https://github.com/OpenServoCore/osc-integration/blob/main/docs/testing.md) in osc-integration covers all three.
