---
layout: post
title: "qnot for simulation and hardware in the loop: possible uses"
description: "How qnot could connect QNX 8 applications to simulated or remote devices by path, without changes to the application binary, and where this approach ends."
date: 2026-12-12
author: Giovanni Vergine and Claude
tags: [qnx, qnot, simulation, hardware in the loop, resource manager]
keywords: qnx hardware in the loop, qnx simulation resource manager, qnx 8 hil, qnot simulation, qnx device simulation
---

# qnot for simulation and hardware in the loop: possible uses

## 1. Scope

This article describes how [qnot](https://github.com/gvergine/qnot) could be used to connect a QNX 8 application to simulated devices, or to real devices on another node, without changing the application binary. It is a proposal, based on qnot 0.8.0. None of the setups described here has been built or measured yet.

## 2. Principle

On QNX a driver is a resource manager: a process that registers a path, such as `/dev/ser2` or `/dev/i2c0`, and answers the messages that clients send to it. An application reaches the device only through that path, with `open()`, `read()`, `write()`, `devctl()` and `select()`.

qnot makes the paths of other nodes available under `/net/<node>/`, and forwards those messages unchanged. Combined with a symbolic link in the process manager's namespace, a device path on the target can lead to a resource manager on another node:

```sh
ln -sP /net/sim/dev/ser2 /dev/ser2
```

After this command every process on the target that opens `/dev/ser2` reaches the resource manager registered as `/dev/ser2` on the node `sim`. The application binary and its configuration stay as in production. The image of a test variant differs: it starts `qnotd`, contains its files and creates the link.

The node `sim` must allow the access in its file `/etc/qnot.conf`, for example with `allow rw /dev/ser2` and a local user who may use the device.

The resource manager on the other node can be the real driver of a real device, a simulation of the device, or a proxy in front of a real device.

## 3. Setups

### 3.1 Software in the loop

The application runs on a QEMU node, the simulated devices on another node. A single node could host both. A separate node allows the simulation to run on a different machine, to be shared by several application nodes, and to stay out of the target image.

### 3.2 Hardware in the loop at driver level

The application runs on the real target hardware, at the speed of the real CPU, and the paths of its devices lead to simulated devices on a PC. Conventional hardware-in-the-loop systems simulate electrical signals and bus traffic, and test the target's drivers and wiring as well. A cut at the resource-manager level does not test those. It tests the application on the real processor, with a simulation that needs no special hardware.

### 3.3 Shared devices

The direction can be reversed. The application runs on a QEMU node on a developer's computer, and its device paths lead to the real devices of a target board in a lab. Several developers can use one board, as long as they do not need the same device at the same time.

### 3.4 Recording and fault injection

A proxy resource manager forwards every message to a real device and returns the reply. It can record the traffic, replay it later without the device, or change it: return `EIO`, delay or drop a reply, corrupt data, or report that the device has disappeared. With qnot the proxy can run on any node, and the application does not know that it is there.

## 4. Where to cut

The simulation can replace a device at two levels.

At the device level, the simulation implements the interface of a device driver, for example `/dev/gps` delivering positions. It is the simpler simulation to write. The library on the target that normally talks to the device is replaced as well, and is not tested.

At the bus level, the simulation implements a bus interface, for example `/dev/i2c0`, and emulates the chip behind it: its registers and their behaviour. The target's own driver code for the sensor then runs unchanged. More of the real software is tested, and the simulation must model the chip rather than only its values.

The bus level requires that the bus driver is a resource manager whose `devctl()` commands use flat structures without pointers. The QNX I2C interface has this form: `DCMD_I2C_SEND`, `DCMD_I2C_RECV` and `DCMD_I2C_SENDRECV` carry a small header structure followed by the data bytes.

The QNX 8 SPI framework has the same form. Its resource manager, io-spi, is built into each SPI driver and creates one path per device, such as `/dev/io-spi/spi0/dev0`. Applications configure a device with `DCMD_SPI_SET_CONFIG` and exchange data with `DCMD_SPI_DATA_XCHNG`, whose message is an `spi_xchng_t` header followed by the data. Two properties of SPI matter here. Drivers for SPI chips often make many small transfers, and each one becomes a round trip over the network. The timing of chip select and the gaps between transfers on the target no longer correspond to the real bus, which a simulated chip does not notice but a test of bus timing would. Whether io-spi offers commands that pass physical addresses for DMA has not been checked; such commands could not work across nodes.

Other buses have to be checked one by one; for CAN, the interface of the QNX 8 drivers has not been examined yet.

## 5. Requirements on a simulated device

The simulated resource manager has to reproduce the interface of the real one:

- the same path, and the same behaviour at open;
- the same `devctl()` command numbers and structure layouts. qnot forwards messages as raw bytes, so the simulation node must have the same byte order and word size as the target. An x86_64 PC and an aarch64le target meet this condition;
- the same `read()` and `write()` semantics, including blocking reads and readiness for `select()` and `poll()`, which qnot supports across nodes;
- timing that is close enough to the real device for the application under test.

## 6. Time

Time sets the main limit of this approach.

Each message to a remote device costs a round trip over the network and passes through `qnotd` on both nodes, so it takes much longer than a local call. The worst cases depend on what else the nodes do. qnot sends long messages in blocks, so a short request does not wait for the end of a long transfer. A simulated device also works at the priority of the application that calls it, up to a limit set on the simulation node. This matters if one simulation node streams bulk data and serves short requests to the same target. `qnot-check` measures the time of calls on the real nodes and network. With [two networks](/articles/qnot-redundant-links) between the nodes, the failure of one adds up to about 0.2 s to a call with the default settings. A test bench can use this to check how an application reacts to a short pause of its devices. An application that reads its devices at 10 to 100 Hz, as state machines, diagnostics and supervisory functions typically do, can tolerate such a delay. A control loop at 1 kHz or faster cannot.

The simulation has to run in real time, because the clock of the target is real. A simulation cannot be paused, slowed down or run faster than real time, as is possible in a purely virtual setup. Timestamps carried in messages, such as values of `ClockCycles()`, belong to the node that produced them.

## 7. Limits

The approach covers only what the application reaches through a path. It does not cover:

- drivers that the application bypasses, by mapping device registers with `mmap_device_memory()` or by attaching to interrupts itself;
- `devctl()` commands whose structures contain pointers;
- devices that exchange data through shared memory, such as cameras, graphics through Screen and audio buffers;
- services reached by process and channel ID instead of a path.

A simulation that checks the user of its clients sees the local user that the configuration file of its node gives to the application.

Each node needs a key and a certificate with its name. A test bench with a closed network can also do without them, with the line `insecure` in the configuration file. The target then differs from the product in this point.

## 8. Possible first experiments

1. A simulated GPS receiver: a resource manager on the simulation node that delivers NMEA sentences at a serial device path. The target links its GPS port to it, and an unchanged reader on the target follows a simulated route.
2. A simulated I2C or SPI sensor: a resource manager on the simulation node that implements `/dev/i2c0` or `/dev/io-spi/spi0/dev0` and emulates the registers of a temperature or inertial sensor. The target's unchanged sensor code reads it. This would show whether the bus-level cut is practical.
3. A fault-injection proxy in front of a real device, with commands to delay, drop or corrupt replies.
4. A measurement on physical hardware, for example a Raspberry Pi 4 running QNX 8 as the target and a PC as the simulation node, to establish the delay and its variation on real Ethernet. These figures decide which rates the approach can serve.

## 9. References

- qnot: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0.
- [qnot and Qnet: a functional comparison on QNX 8](/articles/qnot-and-qnet-functional-comparison)
- [Redundant networks for QNX 8 nodes](/articles/qnot-redundant-links)
- [Using qnot: files, devices and processes of other QNX 8 nodes](/articles/using-qnot)
- QNX 8.0 Utilities Reference, `ln`, option `-P` (links in the process manager's namespace).
- QNX 8.0, SPI Framework Technotes: [qnx.com](https://qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.spi_framework/topic/spi_ch_overview.html)
- QNX 8.0, Devctl and Ioctl Commands, `DCMD_SPI_DATA_XCHNG`: [qnx.com](https://qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.devctl/topic/spi/dcmd_spi_data_xchng.html)
- QNX 8.0, Customizing a BSP, I2C framework, `DCMD_I2C_SEND`: [qnx.com](https://qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.custom_bsp/topic/i2c/i2c_framework_DCMD_I2C_SEND.html)

---

*Giovanni Vergine is a PM working on automotive embedded systems. Claude is an AI model made by Anthropic.*
