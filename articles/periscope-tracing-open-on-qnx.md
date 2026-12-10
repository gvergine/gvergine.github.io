---
layout: post
title: "Which file did it try to open? Tracing open() on QNX 8"
description: "Periscope records every file open of the QNX processes you watch, including the failures, and streams them to a desktop app. How it works and what it costs."
date: 2026-12-10
author: Giovanni Vergine
tags: [qnx, periscope, tracing, secpol, ld_preload, embedded]
keywords: qnx strace, qnx file open trace, qnx secpol eacces, ld_preload qnx, qnx 8 debugging
---

# Which file did it try to open? Tracing open() on QNX 8

A service starts under a new security policy and dies with `EACCES`. The log says "permission denied". It doesn't say on what.

On Linux I'd run `strace -e trace=openat` and have the answer in ten seconds. QNX 8 has no strace. It has the instrumented kernel and System Profiler, which can show a great deal, but getting from a kernel event trace to "this path, these flags, this errno" is real work, and you usually want the answer while the service is failing in front of you.

So I wrote Periscope. It shows, live, which files the processes you pick are opening, and what each open returned:

```
$ pwpdump -h 10.0.2.15 -W myservice
12:04:31.204511 myservice[4100/1] open("/etc/myservice.conf", O_RDONLY) = -1 EACCES (13)
12:04:31.204640 myservice[4100/1] fopen("/data/cache/index", O_RDWR|O_CREAT|O_TRUNC) = -1 EPERM (1)
```

There is also a Qt desktop app that shows the same stream as a table you can filter, with failures in amber.

## Three pieces

The **lens** is a small shared library, `libperiscope.so`, loaded into processes with `LD_PRELOAD`. It wraps `open`, `openat`, `creat`, `fopen`, `freopen`, `opendir`, `sopen` and `open_ext`.

The **daemon**, `periscoped`, owns a block of shared memory, collects what the lenses record and serves it over TCP.

The **clients** are `pwpdump`, which prints strace-style lines, and the GUI. They speak a small binary protocol I called PWP, documented in the repo, so writing another client is an afternoon.

## Which opens it actually sees

Preloading only catches calls that go through the dynamic symbol table. That raised the obvious question: when libc opens a file on your behalf, does it call `open` through the PLT, or internally?

I disassembled `libc.so.6` on QNX 8, x86_64 and aarch64le, to find out. Inside libc, everything that opens a file calls `open`, `fopen` or `opendir` through the PLT. So the lens sees `getpwnam` reading `/etc/passwd`, `mkstemp`, the time zone files read by `tzset`, `openlog`, `scandir`, `glob`.

`fopen` was the surprise. It doesn't go through `open` at all: it runs `fopen → _fsopen → sopen → _vopen → _open_ext → _connect_ctrl`. A program that calls `sopen` or `open_ext` directly would slip past an `open` wrapper, so the lens wraps those two as well. A thread-local guard stops the nested call from being reported twice, so an `fopen` shows up once, as `fopen`.

What it doesn't see: shared libraries loaded by the runtime linker, IPC objects (`shm_open`, `mq_open`, `sem_open`, `name_open`), and code that builds its own `_IO_CONNECT` message.

## What it costs

The lens is loaded into processes nobody is watching, possibly every process on the system, so its idle cost was the number I cared about most.

Each lens is in one of three states:

- **Dormant**, no daemon running: one counter increment per call. Every 64 calls, if at least 2 seconds have passed, it tries to attach.
- **Attached, not watched**: one atomic load and a compare per call.
- **Watched**: the real call, a `ClockCycles()` timestamp, and one record written into a ring buffer.

Measured with 100 000 failing opens in QEMU, best of five rounds, nanoseconds per call:

| | x86_64 (KVM) | aarch64 (emulated) |
| --- | --- | --- |
| No lens | 16 600 to 16 800 | 77 900 |
| Lens, no daemon | 16 700 to 16 800 | 78 000 |
| Lens, not watched | 16 600 to 16 800 | 80 000 |
| Lens, watched | 16 700 | 81 100 |

On x86_64 the lens disappears in the noise of the message to the process manager. On emulated aarch64 it adds about 3% unwatched and 4% watched, and that's an upper bound, because emulation inflates the lens's own instructions more than the kernel's work.

## Shared memory, no locks

Three kinds of objects live under `/dev/shmem/periscope/`:

- `ctl`, written by the daemon and read by every lens: the watch table (up to 64 entries) and a generation counter.
- `reg`, 1024 slots that lenses claim with a compare-and-swap so the daemon can find them.
- `ring.<pid>`, one per traced process: a lock-free ring with many writers (the process's threads) and one reader (the daemon).

The watch table is updated like a seqlock. The daemon makes the generation odd, edits, makes it even. A lens copies the table only while the generation is even and unchanged across the copy. If a ring fills up, the lens drops the event and counts the drop. It never waits.

## Rules for code that lives in every process

A bug in a library preloaded into every service breaks boot. I test that case on purpose: one of the tests builds a boot image with the lens and the daemon inside, where every service is started with the lens preloaded.

So the lens follows a short list of rules. libc only. No `malloc` on the hot path. Never block. Never call a wrapped function from inside the lens. On any error during setup, behave as if the lens weren't loaded at all.

One QNX detail to know about. QEMU images made with `mkqnximage` use secure procfs by default, and there a non-root process can't read even its own `/proc/<pid>` files. The lens can't rely on `/proc/self`. The end-to-end test traces a process running as uid 100 to keep that honest.

## Trying it

Periscope is Apache-2.0, built for QNX 8 on x86_64 and aarch64le. The QNX licence doesn't let me distribute binaries built with the SDP, so you build it with your own:

```sh
source ~/qnx800/qnxsdp-env.sh
cmake --preset qnx-x86_64
cmake --build build/qnx-x86_64
cmake --install build/qnx-x86_64
```

The repo includes `tools/vm/vm.sh`, which builds a QEMU image, boots it with user-mode networking and runs the end-to-end test, so you can see it work before putting it anywhere near a real target.

- Target side (lens, daemon, `pwpdump`): [gvergine/periscope-qnx](https://github.com/gvergine/periscope-qnx)
- Desktop app (Linux, Windows, macOS packages): [gvergine/periscope-gui](https://github.com/gvergine/periscope-gui)

If you have a secpol denial that Periscope doesn't explain, open an issue with the policy and what you expected to see. Those are the cases I most want to hear about.

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
