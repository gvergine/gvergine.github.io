---
layout: post
title: "Periscope: tracing file opens on QNX 8 with a preloaded library"
description: "Design, interception coverage, overhead and limitations of Periscope, a tracer for file open calls of selected processes on QNX 8."
date: 2026-12-10
author: Giovanni Vergine
tags: [qnx, periscope, tracing, secpol, ld_preload]
keywords: qnx file open trace, qnx secpol eacces, ld_preload qnx, qnx 8 tracing
---

# Periscope: tracing file opens on QNX 8 with a preloaded library

## 1. Scope

Periscope records the file open calls of selected processes on a QNX 8 system and delivers them to a client over TCP. For each call it reports the process, the thread, the function, the path, the flags, the result and, on failure, the errno.

The motivating case is the diagnosis of security policy (secpol) denials. A process that fails with `EACCES` or `EPERM` usually does not report the path it attempted to open. QNX 8 provides kernel event tracing through the instrumented kernel and System Profiler, but deriving per-call path and errno information from a kernel trace requires additional processing.

Requirements:

1. Selection of the traced processes at run time, by name or PID.
2. Overhead indistinguishable from measurement noise for processes that are not traced.
3. No effect on the behaviour of the traced process, including in case of internal errors.

## 2. Components

| Component | Description |
| --- | --- |
| Lens, `libperiscope.so` | Loaded with `LD_PRELOAD`. Wraps `open`, `openat`, `creat`, `fopen`, `freopen`, `opendir`, `sopen`, `open_ext` |
| Daemon, `periscoped` | Owns the shared-memory control block and registration table, drains the per-process rings, serves clients |
| Protocol, PWP | Binary protocol over TCP, port 7770, specified in `docs/pwp.md` |
| `pwpdump` | Command-line client with strace-style output |
| Periscope GUI | Qt 6 desktop client (Linux, Windows, macOS) |

Example output of `pwpdump`:

```
$ pwpdump -h 10.0.2.15 -W myservice
12:04:31.204511 myservice[4100/1] open("/etc/myservice.conf", O_RDONLY) = -1 EACCES (13)
12:04:31.204640 myservice[4100/1] fopen("/data/cache/index", O_RDWR|O_CREAT|O_TRUNC) = -1 EPERM (1)
```

## 3. Interception coverage

A preloaded library intercepts only calls resolved through the dynamic symbol table. Coverage therefore depends on how libc calls its own functions. `libc.so.6` of QNX 8 was disassembled for x86_64 and aarch64le, and the findings were confirmed by the end-to-end test on QEMU:

1. Inside libc, functions that open files call `open`, `fopen` or `opendir` through the PLT. Opens performed by `getpwnam`, `getgrnam`, `mkstemp`, `tzset`, `openlog`, `daemon`, `getutent`, `scandir` and `glob` are therefore intercepted.
2. `fopen` does not call `open`. Its call chain is `fopen → _fsopen → sopen → _vopen → _open_ext → _connect_ctrl`. Programs that call `sopen` or `open_ext` directly would not be seen through the `open` wrapper; both functions are therefore wrapped.
3. A thread-local guard suppresses nested reports. An `fopen` is reported once, as `fopen`.
4. `_connect_ctrl` is not wrapped. It has no public prototype in SDP 8, and its other callers (`stat`, `access`, `unlink`, `rename`, `chdir`, `shm_open`) do not open files.

Not intercepted: shared objects loaded by the runtime linker; IPC objects opened through `_connect` (`shm_open`, `mq_open`, `sem_open`, `name_open`); code that sends `_IO_CONNECT` messages directly.

## 4. Lens states and overhead

| State | Work per intercepted call | Transition |
| --- | --- | --- |
| Dormant (no daemon) | One counter increment; every 64 calls, if 2 s have elapsed, one attach attempt | Attach succeeds |
| Attached, not traced | One atomic load and comparison of the generation counter | Generation changes |
| Traced | The original call, a `ClockCycles()` timestamp, one ring record | Generation changes |

Measurement: `tools/vm/vm.sh bench`, 100 000 failing `open()` calls, minimum of 5 rounds, nanoseconds per call, QNX 8 on QEMU.

| Configuration | x86_64 (KVM) | aarch64 (emulated) |
| --- | --- | --- |
| No lens | 16 600 to 16 800 | 77 900 |
| Lens, no daemon | 16 700 to 16 800 | 78 000 |
| Lens, not traced | 16 600 to 16 800 | 80 000 |
| Lens, traced (one event per call) | 16 700 | 81 100 |

On x86_64 the difference is within the variation of the message exchange with the process manager. On aarch64 the lens adds approximately 3% when not traced and 4% when traced. Because emulation increases the cost of the lens's own instructions more than that of the kernel's work, the aarch64 figures are an upper bound.

## 5. Shared memory

On QNX the objects reside under `/dev/shmem/periscope/`.

| Object | Writer | Readers | Content |
| --- | --- | --- | --- |
| `ctl` | daemon | every lens, read-only | Magic, layout version, generation, daemon PID, default ring size, 64 watch entries |
| `reg` | each lens, one slot | daemon | 1024 PID slots, claimed by compare-and-swap |
| `ring.<pid>` | threads of that process | daemon | Ring header and data area |

The ring is lock-free with multiple writers and a single reader. The reader zeroes consumed space. When a ring is full, the event is dropped and counted; writers never wait.

The watch table is updated with a seqlock protocol: the daemon sets the generation to an odd value, modifies the table and sets it to an even value. A lens copies the table only while the generation is even and unchanged for the duration of the copy.

On exit, and on start for a block left by a terminated daemon, the daemon sets the generation to a reserved value. Lenses then return to the dormant state and attach to the new block. Lenses never unmap a control block, since another thread may be reading it; each daemon restart therefore leaves two small mappings per process.

## 6. Constraints on the lens

The lens is loaded into processes that are not under investigation, potentially all services of the system. A defect in it can prevent the system from booting. The implementation follows these rules:

1. libc only.
2. No dynamic allocation on the call path.
3. No blocking operations.
4. No calls to wrapped functions from within the lens.
5. On any error during initialisation, the process continues as if the lens were not loaded.

The QEMU images built with `mkqnximage` use secure procfs by default, in which a non-root process cannot read its own `/proc/<pid>` entries. The lens does not use `/proc/self`; the end-to-end test traces a process running as uid 100 to verify this. A separate test builds a boot image containing the lens and the daemon, with every service started with the lens preloaded.

## 7. Limitations

1. Opens listed as not intercepted in section 3.
2. Events are lost when a ring is full; the loss is counted and reported.
3. On Linux, glibc's `fopen` is reported, but opens performed inside other glibc functions are not.
4. Distribution is in source form only. Binaries built with the QNX SDP cannot be redistributed under its licence.

## 8. Build and availability

```sh
source ~/qnx800/qnxsdp-env.sh
cmake --preset qnx-x86_64          # or qnx-aarch64le
cmake --build build/qnx-x86_64
cmake --install build/qnx-x86_64
```

`tools/vm/vm.sh` builds a QEMU image with `mkqnximage`, boots it with user-mode networking and runs the end-to-end test.

- Target components: [gvergine/periscope-qnx](https://github.com/gvergine/periscope-qnx), Apache-2.0
- Desktop client: [gvergine/periscope-gui](https://github.com/gvergine/periscope-gui), Apache-2.0

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
