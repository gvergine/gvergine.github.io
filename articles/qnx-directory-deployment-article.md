---
layout: post
title: "Copying Directories in QNX Buildfiles Considered Harmful"
description: "Why deploying a whole host directory into a QNX IFS with mkifs causes non-reproducible images, bloat and hidden dependencies, and how to find and replace those lines."
date: 2026-02-18
author: Giovanni Vergine
tags: [qnx, embedded, buildfiles, mkifs, automotive, best-practices, rtos]
keywords: qnx buildfile, mkifs, type=dir, qnx ifs image, qnx buildfile best practices, qnx buildfile validation, embedded systems, automotive software
---

# Copying directories in QNX buildfiles considered harmful

Almost every QNX buildfile I have seen has a line like this somewhere:

```
/etc = /home/build/config
```

I think it should go. Here is why, and what I replace it with.

## What mkifs does with it

Most lines in a buildfile name one file on the host and one path on the target:

```
/proc/boot/slogger2 = slogger2
/proc/boot/devb-sdmmc = devb-sdmmc
[uid=0 gid=0 perms=0755] /usr/sbin/io-pkt-v6-hc = io-pkt-v6-hc
```

You can point at any file in the finished IFS and find the line that put it there.

`/etc = /home/build/config` is different. If `/home/build/config` happens to be a directory on the host, mkifs walks it recursively and copies whatever it finds into `/etc` on the target: every file, every subdirectory, as they are at the moment mkifs runs.

That last part is the problem. The content of that directory belongs to whoever wrote to it last. That might be your build system, a colleague, the CI job, a debug config somebody forgot, or a core dump from yesterday's crashed unit test. mkifs packs all of it, and the image boots with all of it.

## What goes wrong

### The same buildfile gives different images

Run the build twice on the same machine and you can get two different IFS files. Someone added a file to the source directory in between, or deleted one. No error, no warning, no diff to look at. Tuesday's image works and Wednesday's doesn't, and the buildfile has not changed.

For automotive projects this is a real compliance issue. ISO 26262 expects you to show exactly what software is deployed on each ECU, and a line that means "whatever was in that folder" can't show that.

### The image grows and nobody knows why

The whole IFS is loaded into RAM at boot. On an automotive SoC the memory budget is shared by dozens of processes, so a few megabytes matter.

I once chased an IFS that had grown by 12 MB between two builds. The buildfile was the same. The sources were the same. The cause was a `.git` directory: the content of the deployed directory had been cloned from a repository, history included, and mkifs copied the history too. Boot time went up measurably.

With directory deployments, every size jump starts a hunt like that one.

### More files on the target than you can account for

Every file in the IFS can be read by processes on the target. A swept-in directory can bring development scripts, build logs with paths and user names, debug symbols, or test configs with credentials. On a safety-critical system you want to list every file on the target and say why it is there. With a directory copy you can only do that by inspecting the host folder at build time, which is the job the buildfile was supposed to do.

### Permissions you didn't set

When you deploy files one by one, you set their attributes:

```
[uid=0 gid=0 perms=0644] /etc/config/network.conf = output/config/network.conf
[uid=0 gid=0 perms=0600] /etc/config/secrets.conf = output/config/secrets.conf
```

The attributes on a `[type=dir]` line apply to the directory entry. The files inside get default attributes. If your security model relies on `secrets.conf` being 0600, a directory copy won't give you that.

A related trap, while we're on attributes. Say a buildfile uses a macro or a variable for the owner:

```
[uid=MY_UID gid=${MY_GID}] /myfile = {
}
```

If neither is defined, mkifs doesn't complain:

```
  42fca0        0     ----     ----     myfile=/tmp/mkxfs.eAcQ5X (4294967295)
```

and on the target the file belongs to root:

```
Welcome to QNX OS 8.0!
# ls -la myfile
-rw-r--r--  1 0 0 0 2026-02-18 22:30 myfile
```

### Dependencies you can't see

Most real QNX systems have more than one image: an IFS for early boot, then an EFS or an NFS mount for the rest. A script that arrives in the IFS through a directory copy, say `/etc/config/startup.sh`, may call something in `/opt/lib/libfoo.so` on the EFS, which isn't mounted yet when the script runs. If every file were listed in the buildfile, a reviewer would have a chance to spot that. Hidden inside a folder, nobody does.

### CI goes green anyway

This one bothers me most. CI builds the image, mkifs exits 0, the job is green. Extra files, missing files, wrong files: none of it fails anything. The pipeline confirms that mkifs ran, which tells you very little about the image.

## Why teams keep doing it

One line is quicker to write than fifty. Drop a file into the folder and it shows up on the target, with no buildfile change, no review and no merge conflict. That is convenient, and it's also exactly the problem.

Then there is legacy. Someone wrote the line years ago, it works, and touching it feels risky. It has survived three product generations because the damage was never traced back to it.

And there was no tooling. As far as I know, until recently nothing could check a QNX buildfile statically. No linter, no validator, nothing in CI beyond the exit code of mkifs. A pattern you can't detect doesn't get fixed.

## Finding them

Grepping for `type=dir` finds only some of them. A deployment copies a directory in two cases:

1. The attributes say `type=dir` and there is a source path after the `=`.
2. There is no `type=dir`, but the source path happens to be a directory on the host.

The second case is nastier, because you can't tell from the buildfile. Any line with a source path might be a directory copy, and you only find out at build time, on the build machine.

A `type=dir` line without a source path is fine. It creates an empty directory, which is how you make sure `/var/run` or `/tmp` exists:

```
# fine: creates an empty directory on the target
[type=dir] /var/run

# fine: empty directory with explicit permissions
[type=dir uid=0 gid=0 perms=0755] /var/log

# copies everything in the host directory
[type=dir] /etc = /home/build/config

# also a directory copy, with no type=dir to warn you
[uid=0 gid=0 perms=0755] /opt/plugins = ${STAGE_DIR}/plugins
```

In the last line, `${STAGE_DIR}` means even the source path depends on the build environment.

## Replacing them

List every file and deploy each one:

```
# before
/etc = /home/build/config

# after
[uid=0 gid=0 perms=0644] /etc/network.conf = /home/build/config/network.conf
[uid=0 gid=0 perms=0644] /etc/system.conf = /home/build/config/system.conf
[uid=0 gid=0 perms=0600] /etc/auth.conf = /home/build/config/auth.conf
```

More lines, and you have to touch the buildfile whenever a config file is added. Good. Adding a file to the image should be a decision somebody reviews, and it should show up in the git log.

### Directories with hundreds of files

Plugin or resource directories can hold hundreds of files, and nobody will maintain that list by hand. Three things that work:

- **Generate the list.** A script scans the directory and writes the deployment lines as part of the build. The output is deterministic and you can diff it between builds, so an added or removed file shows up in review.
- **Keep it in a fragment.** Put the generated lines in their own file and include or concatenate it into the main buildfile, so the hand-written part stays readable.
- **Let a validator write the first version.** The `standalone-validator` example in [qnx-buildfile-lang](https://github.com/gvergine/qnx-buildfile-lang) flags directory deployments, walks the source directory and prints the per-file lines:

```bash
java -jar standalone-validator.jar -r suggestions.txt my.build
```

```
WARNING in my.build: Directory deployment: /etc = /home/build/config
  Suggestion — replace with individual file deployments:
    /etc/auth.conf = /home/build/config/auth.conf
    /etc/network.conf = /home/build/config/network.conf
    /etc/system.conf = /home/build/config/system.conf
```

## The other buildfile bugs

Directory copies are one problem among several. The ones that cost me the most time were smaller: a misspelled attribute, a `perms` value in the wrong format, the same path deployed twice with different attributes, a `${VAR}` that the build environment never set.

I check buildfiles in this order, before mkifs runs:

1. **Parse.** Unclosed brackets, broken attribute sections, missing paths. mkifs would find these too, ten minutes into the build. A parser finds them in the editor.
2. **Substitute variables.** Many checks are meaningless on raw text: `/usr/lib` is a valid path, `${STAGE_DIR}/lib` could be anything. Substituting also tells you which variables are undefined, which matters given the uid example above.
3. **Check attributes.** Known names only, values of the right type: `perms` octal, `uid` and `gid` numeric, `type` one of `file`, `dir`, `link`, `fifo`. This catches `[perm=0755]` and `[tpye=link]`, which mkifs ignores or reads in ways you didn't intend.
4. **Look for duplicate paths.** Two lines for the same target path means one silently wins. It's nearly always a copy-paste slip or a badly resolved merge.
5. **Flag directory deployments**, as above.
6. **Run your own rules.** Every project has conventions: binaries only under `/proc/boot`, no `perms=0777`, some paths reserved.

For the last step, qnx-buildfile-lang loads custom validators from a JAR. This one forbids world-writable files:

```java
public class MyProjectValidator extends BaseDSLValidator {

    @Check
    public void noWorldWritable(DeploymentStatement ds) {
        // Forbid perms=0777 in production buildfiles
        if (ds.getAttributesection() == null) return;
        ds.getAttributesection().getAttributes().forEach(attr -> {
            if (attr instanceof ValuedAttribute va) {
                if ("perms".equals(va.getName()) && "0777".equals(va.getValue())) {
                    warning("World-writable permissions are not allowed",
                        ds, BuildfileDSLPackage.Literals.DEPLOYMENT_STATEMENT__PATH,
                        "worldWritable");
                }
            }
        });
    }
}
```

Build it into a JAR, pass it with `-c`, and it runs next to the standard checks. A rule in a JAR gets enforced. A rule on a wiki page mostly doesn't.

## In CI

All of it fits in one CI step, before mkifs:

```bash
java -jar standalone-validator.jar \
    --strict-vars \
    -W \
    -c my-project-validator.jar \
    -r validation-report.txt \
    src/ifs/*.build
```

`--strict-vars` fails on undefined variables, `-W` fails on warnings as well as errors, `-c` loads your rules, `-r` writes a report you can archive for audits. Exit code 0 means clean and 1 means something failed, so Jenkins, GitLab CI or GitHub Actions can use it as is.

## In the editor

The same checks run while you type, in the VS Code and Eclipse plugins of [qnx-buildfile-lang](https://github.com/gvergine/qnx-buildfile-lang). Unknown attributes get a red underline and a quick fix for the likely typo, duplicate paths get a warning, `[` offers the list of valid attributes, and the outline shows the structure of the file.

![](vscode_plugin.gif)

The VS Code extension talks to a language server, so validation runs in the background as you edit. For the directory check, point the `qnx-buildfile-lang.customValidatorJarPath` setting at the validator JAR and the warning "Copying whole directories from host is considered harmful" appears on the line itself.

I'd like buildfiles to get the review and tooling source code gets. They decide what runs on the target, with which permissions and which libraries, and today most of them are edited by hand and checked by nothing but mkifs's exit code.

---

*Giovanni Vergine is a PM working on automotive embedded systems.*

*[qnx-buildfile-lang](https://github.com/gvergine/qnx-buildfile-lang) is an open-source toolkit for parsing, validating and analysing QNX buildfiles, available as a VS Code extension, an Eclipse plugin, a CLI tool and a Java library on [Maven Central](https://central.sonatype.com/search?q=qnx.buildfile.lang). It is listed on the [QNX Community Projects](https://gitlab.com/qnx/projects) page.*
