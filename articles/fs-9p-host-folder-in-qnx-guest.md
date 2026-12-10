---
layout: post
title: "fs-9p: a virtio-9p file system for QNX 8 guests on QEMU"
description: "Purpose, semantics, measured performance and restrictions of fs-9p, a QNX 8 resource manager that mounts a host directory over virtio-9p."
date: 2026-12-10
author: Giovanni Vergine
tags: [qnx, qemu, virtio, 9p]
keywords: qnx virtio-9p, qnx 9p2000.L, qnx qemu shared folder, qnx 8 aarch64 qemu
---

# fs-9p: a virtio-9p file system for QNX 8 guests on QEMU

## 1. Scope

fs-9p is a QNX 8 resource manager that implements the client side of the 9P2000.L protocol over QEMU's virtio-9p device. It mounts a directory of the host in the guest without a network stack.

Intended use: during development, the guest boots a minimal IFS, while programs, shared libraries, tools and data remain in a host directory and are executed from the mount. A rebuilt program is available in the guest without rebuilding the image or copying files.

## 2. Usage

Host:

```
qemu-system-aarch64 -M virt ... \
  -fsdev local,id=fs0,path=/some/dir,security_model=mapped-xattr \
  -device virtio-9p-device,fsdev=fs0,mount_tag=hostshare
```

Guest:

```
fs-9p hostshare /mnt/host      # mount
slay fs-9p                     # unmount
```

## 3. Dependencies and privileges

fs-9p requires only `procnto` and the C runtime libraries, and can therefore be started from the IFS. It runs without root with three abilities: `mem_phys`, `interrupt` and `pathspace`. The mount is `nosuid`. POSIX permissions are enforced in the guest.

## 4. Semantics

Supported: read, write, create, truncate, `chmod`, `chown`, `utime`, `fsync`, `mkdir`, `rmdir`, `rename`, symbolic and hard links, `df`, execution of programs from the mount. Multiple requests may be in flight; signals interrupt long transfers; timeouts are recovered; an optional metadata cache is available.

Differences from a local file system:

| Aspect | Behaviour |
| --- | --- |
| Writes | Write-through. Each `write()` reaches the host before returning. `fsync()` additionally requests a flush on the host |
| Append | With `O_APPEND` the host file is opened in append mode; appends from guest and host do not overwrite each other |
| Special files | `mkfifo` and `mknod` fail with `ENOTSUP` |
| Truncation | Only the file size can be set. Freeing a range that does not reach the end of the file fails with `ENOTSUP`; `posix_fallocate()` extends without reserving space |
| Removed open files | Remain usable if opened with `open()` |
| Full host disk | Writes and `mkdir` fail with `ENOSPC`; reads, listings and removals continue to work |
| Read-only mount (`-o ro`) | Modifying operations fail with `EROFS` |

## 5. Performance

Conditions: measured on 2026-10-04 with `tests/integration/bench.sh`; QEMU 10.2.1 with TCG (aarch64 guest emulated on an x86_64 host); `-smp 2`; 1 GiB guest RAM; `security_model=none`; host directory on an ext4 file system on NVMe with warm page cache. Single runs; repeated runs of large transfers varied by up to ±25%. Reference: the guest's QNX6 disk (virtio-blk) in the same VM.

Sequential transfers, 32 MiB file, `dd`, default msize 512 KiB:

| Request size | fs-9p | QNX6 disk |
| --- | --- | --- |
| read 1 MiB | 160–188 MB/s | 487 MB/s |
| write 1 MiB | 160–176 MB/s | 322 MB/s |
| read 64 KiB | 105–112 MB/s | 231 MB/s |
| write 64 KiB | 86–101 MB/s | 121 MB/s |
| read 4 KiB | 14–15 MB/s | 27 MB/s |
| write 4 KiB | 12–13 MB/s | 16 MB/s |

Large transfers reach approximately 40–50% of the local disk. Each request is copied from the client message into the DMA buffer, and in an emulated guest each copy is emulated. For small requests the per-request costs (QNX message passing, virtqueue round trip, emulation) dominate in both cases.

Small files, 500 files:

| Operation | fs-9p | QNX6 disk |
| --- | --- | --- |
| create | 428–475 /s | 691 /s |
| `stat` (`ls -l`) | 1259 /s | 2600 /s |
| open, read, close | 807–852 /s | 1127 /s |
| unlink | 498–514 /s | 1304 /s |

Each operation consists of several 9P round trips; without the cache, each lookup walks from the root. For trees that change rarely on the host, `cache=MS` (for example `cache=5000`) approximately doubles the rate of repeated `stat`. With two concurrent clients, `requests=4` (the default) allows both to proceed in parallel; `requests=1` serialises them.

msize 1 MiB measured within noise of 512 KiB. The 512 KiB default uses approximately 1 MiB of physically contiguous DMA memory per mount.

## 6. Restrictions

1. **Architecture.** aarch64le QNX 8.0 guests on QEMU's `virt` machine, virtio-mmio transport, QEMU 8.2 or later. On x86 machines QEMU attaches the 9P device to PCI, which fs-9p does not support. x86_64 guests have not been tested.
2. **Host symbolic links with `mapped-xattr`.** In this security model QEMU stores guest symbolic links as regular files and opens link targets with `O_NOFOLLOW`. Symbolic links created on the host can then not be read (`Treadlink` fails with `ELOOP`). Linux guests show the same behaviour. With `security_model=none` or `passthrough` they are readable.

## 7. Implementation references

The protocol library was written without reuse of Linux code. Message layouts, flag and attribute values, and the Linux errno numbers translated by fs-9p were taken from the Linux kernel's 9P client (`include/net/9p/9p.h`, `net/9p/client.c`, `net/9p/protocol.c`), which is the de facto specification of 9P2000.L, and from `asm-generic/errno*.h`. The virtio transport follows the OASIS VIRTIO specification, version 1.2. The tests compare fs-9p's behaviour with QEMU's `v9fs_*` trace events.

## 8. Build and availability

QNX SDP 8.0, CMake 3.20 or later:

```
source ~/qnx800/qnxsdp-env.sh
cmake -S . -B build-qnx -DCMAKE_TOOLCHAIN_FILE=cmake/qnx8-aarch64le.cmake
cmake --build build-qnx
cmake --install build-qnx --prefix ~/fs-9p-install
```

`sbin/fs-9p` is added to the image; for images built with `mkqnximage`, through `local/snippets/system_files.custom`. The user guide in the repository contains the complete QEMU command line, the options and the full list of behavioural differences.

Source: [gvergine/qnx-fs-9p](https://github.com/gvergine/qnx-fs-9p), Apache-2.0, distributed as source.

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
