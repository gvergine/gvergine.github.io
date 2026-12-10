---
layout: post
title: "Opening up a QNX IFS you didn't build"
description: "ifsx extracts a QNX IFS boot image into a folder with a buildfile that can pack it again. What it recovers, what it can't, and why."
date: 2026-12-10
author: Giovanni Vergine
tags: [qnx, ifs, mkifs, dumpifs, embedded, tools]
keywords: qnx ifs extract, qnx dumpifs, qnx repack ifs, qnx boot image, mkifs buildfile from image
---

# Opening up a QNX IFS you didn't build

Sooner or later you get an IFS without its buildfile. It came from a supplier, or from a release three years old, or from a CI job whose scripts have since been rewritten. And you need to know what's in it, or change one config file and boot it again.

The SDP gives you `dumpifs`, which lists an image and can extract files from it. Going back the other way, from an extracted folder to an image, is up to you. ifsx does both directions.

```
ifsx extract boot.ifs boot_extracted
# look around, edit a file
ifsx pack boot_extracted boot-patched.ifs
```

## What extraction produces

ifsx runs `dumpifs` at its highest verbosity (`-vvvvv`) and parses the output with a small state machine. At that level dumpifs prints everything ifsx needs: every entry with its offset, size, mode, owner and inode, the image and startup headers, and the full body of the startup script.

The output folder holds three things:

- the file tree, as it was in the image;
- `_ifsx.build`, a buildfile that describes that tree;
- `_ifsx.meta`, everything a buildfile can't express: image flags, the startup header fields, the trailer, the root attributes. `ifsx pack` uses it to call mkifs with the right options.

The generated buildfile keeps the attributes of every entry, and lists files in the order of their offsets in the original image. Directories and symlinks come just before their first child. I wanted the repacked image to look like the original as far as possible, not only to contain the same files.

The startup script comes back as a real `[+script]` section. One detail there: dumpifs prints script attributes with spaces inside the brackets, `[ +session ]`, and ifsx writes them back as `[+session]` so mkifs accepts them.

## What it can't get back

The boot section.

In a buildfile, the block that names the startup program and its options, the `PATH` and `LD_LIBRARY_PATH` for the boot, and the `procnto` variant doesn't come back out of dumpifs's report in a form ifsx can rebuild reliably.

So ifsx writes that part as a commented-out template at the top of `_ifsx.build`:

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

The image address is real. It's computed from the startup header, `image_paddr` minus `preboot_size`. The rest is a placeholder, and you have to fill it in for your board. I'd rather leave an honest TODO than generate a boot line that looks right and isn't.

## Hooks

Before or after each extract or pack, ifsx can run your own executables. Put them in `~/.ifsx/hooks/pre-extract`, `post-extract`, `pre-pack` or `post-pack`, or name them on the command line with `--post-extract=...`. Each gets the IFS path and the directory as arguments, and a non-zero exit aborts the operation.

That's handy for checks before packing, or for an edit you'd otherwise forget to repeat. It also handles a case that comes up with real images: an IFS inside an IFS. This hook, run after extraction, extracts every nested `.ifs` it finds, recursively:

```sh
#!/bin/sh
set -e
for file in `find $2 -name "*.ifs"`; do
    echo "Extract $file in ${file}_extracted"
    ifsx extract $file --post-extract=recursive.sh ${file}_extracted
done
```

## Three front ends

The same core library runs behind three interfaces:

- a **CLI**, packaged as a `.deb` on Linux (with a man page) and an `.msi` on Windows;
- a **JavaFX desktop app** with Extract, Pack and Inspect tabs. Inspect browses an image without extracting it: click an entry and you see its type, size, offset, mode, owner and inode;
- a **servlet** for Tomcat, if you want it on a shared machine.

It needs Java 17, and `dumpifs` and `mkifs` on the `PATH`, so source the SDP first. ifsx wraps the official tools. It doesn't reimplement the IFS format, and I think that's the right call: when QNX changes something, the SDP's own tools change with it.

Apache-2.0: [gvergine/ifsx](https://github.com/gvergine/ifsx)

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
