---
layout: post
title: "Stop rebuilding the image: a host folder inside a QNX 8 guest"
description: "fs-9p is a QNX resource manager that mounts a host directory in a QNX 8 guest on QEMU over virtio-9p, so you can run programs straight from your build folder."
date: 2026-12-10
author: Giovanni Vergine
tags: [qnx, qemu, virtio, 9p, embedded, development]
keywords: qnx qemu shared folder, qnx virtio-9p, qnx 9p2000.L, qnx 8 qemu aarch64, qnx resource manager
---

# Stop rebuilding the image: a host folder inside a QNX 8 guest

The usual loop for testing QNX code in QEMU goes: build on the host, put the binary in the image, rebuild the image, reboot the VM, test. Or set up networking in the guest and copy files with scp each time. Both work, and both get tedious when you do it forty times a day.

Linux guests solved this long ago with virtio-9p: QEMU shares a host directory and the guest mounts it. QNX had no driver for it, so I wrote one. It's called fs-9p.

## What it looks like

On the host, give QEMU a directory to share:

```
qemu-system-aarch64 -M virt ... \
  -fsdev local,id=fs0,path=/some/dir,security_model=mapped-xattr \
  -device virtio-9p-device,fsdev=fs0,mount_tag=hostshare
```

In the guest:

```
fs-9p hostshare /mnt/host
```

That's it. `/mnt/host` is now your host directory. To unmount, `slay fs-9p`.

## Why that changes the workflow

fs-9p starts from the IFS and needs nothing but `procnto` and the C runtime libraries. No network stack, no disk driver. So the boot image can stay tiny, and everything else (your programs, their shared libraries, tools, test data) lives in a folder on the host and runs straight from the share.

Rebuild on the host, run in the guest. No image to rebuild, nothing to copy.

For that to work, the share has to behave like a real filesystem, and most of the time went into that part. Permissions and ownership, symlinks and hard links, atomic renames, truncate, `fsync`, running executables from it. POSIX permissions are enforced in the guest, and the share is mounted `nosuid`.

It can keep several requests in flight, signals interrupt long transfers, it recovers from timeouts and unmounts cleanly. It also runs without root, with three abilities: `mem_phys`, `interrupt` and `pathspace`.

## How fast

Measured on QEMU 10.2.1 with TCG, so an aarch64 guest emulated on an x86_64 host, two CPUs, 1 GiB of RAM, the share on an NVMe disk. The comparison is the guest's own QNX6 disk in the same VM.

| 32 MiB file, `dd` | Share (default msize 512 KiB) | QNX6 disk |
| --- | --- | --- |
| read, 1 MiB requests | 160–188 MB/s | 487 MB/s |
| write, 1 MiB requests | 160–176 MB/s | 322 MB/s |
| read, 4 KiB requests | 14–15 MB/s | 27 MB/s |
| write, 4 KiB requests | 12–13 MB/s | 16 MB/s |

Big transfers reach about 40 to 50% of the local disk. Each request is copied from the client's message into the DMA buffer, and in an emulated guest every copy is emulated too. Small requests are close to local, because there the fixed costs dominate on both sides: QNX message passing, the virtqueue round trip, the emulation.

Small files are where you notice it most. `ls -l` on a tree runs at about 1259 stats a second against 2600 on the QNX6 disk, because every lookup is a few 9P round trips. If the tree rarely changes on the host, the `cache=` option (for example `cache=5000`) roughly doubles that.

## The catches

**aarch64 only.** fs-9p drives virtio-9p over the virtio-mmio transport on QEMU's `virt` machine, aarch64le QNX 8.0, QEMU 8.2 or later. On x86 QEMU machines the 9P device sits on PCI, which fs-9p doesn't drive, and I've never tested an x86_64 guest.

**Host symlinks and `mapped-xattr`.** With `security_model=mapped-xattr`, the usual choice when running QEMU without root, QEMU stores the guest's symlinks as regular files. Real symlinks that already exist on the host then can't be read: `ls -l` reports "Too many levels of symbolic links". A Linux guest sees exactly the same thing, it's QEMU's behaviour. With `security_model=none` they work.

**No special files.** `mkfifo` and `mknod` on the share fail with `ENOTSUP`. A FIFO on a host folder would mean nothing to QNX anyway.

**Write-through.** Every `write()` reaches the host before it returns. There's no write-back cache, by design.

## Under the hood

The protocol is 9P2000.L, the Linux variant of Plan 9's file protocol. There's no formal spec for the `.L` part beyond the Linux kernel's own 9P client, so that client, together with the kernel's errno headers, served as the reference for message layouts and values. No Linux code went into fs-9p: the protocol library was written from scratch, and the virtio side follows the OASIS VIRTIO 1.2 specification.

The tests check fs-9p against QEMU's own `v9fs_*` trace events, so a test can tell what reached the host, not only what the guest believed it sent.

## Getting it

Apache-2.0, distributed as source. You need QNX SDP 8.0 to build it:

```
source ~/qnx800/qnxsdp-env.sh
cmake -S . -B build-qnx -DCMAKE_TOOLCHAIN_FILE=cmake/qnx8-aarch64le.cmake
cmake --build build-qnx
cmake --install build-qnx --prefix ~/fs-9p-install
```

Put `sbin/fs-9p` in your image (with `mkqnximage`, one line in `local/snippets/system_files.custom`), start QEMU with the two options above, and mount. The user guide in the repo has the full QEMU command line, the tuning options and a list of every place where the share behaves differently from a local disk.

[gvergine/qnx-fs-9p](https://github.com/gvergine/qnx-fs-9p)

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
