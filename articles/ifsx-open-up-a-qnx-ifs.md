---
layout: post
title: "ifsx: extraction and repacking of QNX IFS images"
description: "How ifsx reconstructs a buildfile from a QNX IFS image, which information cannot be recovered, and the available interfaces."
date: 2026-12-10
author: Giovanni Vergine and Claude
tags: [qnx, ifs, mkifs, dumpifs]
keywords: qnx ifs extract, qnx dumpifs, qnx repack ifs, mkifs buildfile from image
---

# ifsx: extraction and repacking of QNX IFS images

## 1. Scope

ifsx extracts a QNX IFS image into a directory together with a buildfile, and packs such a directory into an IFS image again. It is intended for images whose original buildfile is not available, for inspection of their content and for limited modification.

```
ifsx extract boot.ifs boot_extracted
ifsx pack boot_extracted boot-patched.ifs
```

ifsx does not parse the IFS format itself. It runs `dumpifs` and `mkifs` from the QNX SDP, which must be present in `PATH`.

## 2. Extraction

ifsx runs `dumpifs -vvvvv` and parses its output with a line-oriented state machine. At this verbosity `dumpifs` reports each entry with offset, size, mode, owner and inode, the image and startup headers, and the complete body of the startup script.

Output directory:

| Item | Content |
| --- | --- |
| File tree | The files of the image at their target paths |
| `_ifsx.build` | Buildfile describing the tree |
| `_ifsx.meta` | Information not expressible in a buildfile: image header flags, startup header fields, trailer, root attributes. Used by `ifsx pack` to set the `mkifs` options |

## 3. Generated buildfile

1. Each entry carries its original attributes.
2. Files are listed in the order of their offsets in the original image. Directories and symbolic links are listed before their first child.
3. The startup script is written as a `[+script]` section. `dumpifs` prints script attributes with inner spaces (`[ +session ]`); ifsx writes them in the form accepted by `mkifs` (`[+session]`).

## 4. Information not recovered

The boot section of the original buildfile (startup program and its options, boot-time `PATH` and `LD_LIBRARY_PATH`, `procnto` variant) is not reconstructed from the `dumpifs` report. ifsx writes a commented template at the start of `_ifsx.build`:

```
# TODO edit and uncomment the following section:
# [image=0x...]
# [virtual=x86_64,multiboot] boot = {
#     startup-x86 -v -D8250..115200 -zz
#     PATH=/proc/boot
#     LD_LIBRARY_PATH=/proc/boot
#     procnto-smp-instr
# }
```

The `image` address is computed from the startup header as `image_paddr − preboot_size`. The remaining lines are placeholders and must be replaced with the values for the target board before packing.

## 5. Hooks

Executables can run before or after each operation. They are taken from `~/.ifsx/hooks/pre-extract`, `post-extract`, `pre-pack` and `post-pack`, or given on the command line (`--pre-extract`, `--post-extract`, `--pre-pack`, `--post-pack`, repeatable, executed in the given order). Each receives the IFS path and the directory as positional arguments. A non-zero exit status aborts the operation.

Example: a post-extract hook that extracts nested IFS images recursively.

```sh
#!/bin/sh
set -e
for file in `find $2 -name "*.ifs"`; do
    echo "Extract $file in ${file}_extracted"
    ifsx extract $file --post-extract=recursive.sh ${file}_extracted
done
```

## 6. Interfaces and requirements

| Interface | Notes |
| --- | --- |
| CLI | `extract` and `pack` commands; `.deb` package with man page on Linux, `.msi` on Windows |
| Desktop application | JavaFX; Extract, Pack and Inspect tabs. Inspect lists an image without extracting it and shows type, path, size, offset, mode, owner, inode and link target per entry |
| Servlet | For deployment on Tomcat |

Requirements: Java 17 or later; `dumpifs` and `mkifs` in `PATH` (the SDP environment must be sourced).

## 7. Design note

Delegating image parsing and generation to the SDP tools keeps ifsx consistent with the IFS format of the installed SDP version, at the cost of depending on the textual output format of `dumpifs`.

## 8. Availability

Source: [gvergine/ifsx](https://github.com/gvergine/ifsx), Apache-2.0.

---

*Giovanni Vergine is a PM working on automotive embedded systems. Claude is an AI model made by Anthropic.*
