---
layout: post
title: "Directory deployments in QNX buildfiles: effects and alternatives"
description: "Analysis of deployment statements that copy a host directory into a QNX IFS with mkifs, their effects on reproducibility, image content and verification, and alternatives."
date: 2026-02-18
author: Giovanni Vergine
tags: [qnx, buildfiles, mkifs, ifs, validation]
keywords: qnx buildfile, mkifs, type=dir, qnx ifs image, qnx buildfile validation
---

# Directory deployments in QNX buildfiles: effects and alternatives

## 1. Scope

This note examines buildfile deployment statements whose source is a directory on the build host, for example:

```
/etc = /home/build/config
```

It describes how `mkifs` processes such statements, the consequences for the resulting IFS image, how the statements can be detected, and how they can be replaced. Section 7 describes a general validation sequence for buildfiles, of which the detection of directory deployments is one step.

## 2. Processing by mkifs

A deployment statement normally maps one host file to one target path:

```
/proc/boot/slogger2 = slogger2
/proc/boot/devb-sdmmc = devb-sdmmc
[uid=0 gid=0 perms=0755] /usr/sbin/io-pkt-v6-hc = io-pkt-v6-hc
```

Each file in the resulting image can therefore be traced to exactly one statement.

When the source path of a statement is a directory, `mkifs` traverses that directory recursively and adds every file and subdirectory it contains at the time of the build. The set of files added to the image is consequently defined by the state of the host file system, not by the buildfile.

## 3. Effects

### 3.1 Reproducibility

Two builds from the same buildfile on the same machine produce different images if files have been added to or removed from the source directory between them. `mkifs` reports no difference. In projects subject to ISO 26262, where the deployed software of each ECU must be identified, a statement whose content is determined at build time does not satisfy that requirement.

### 3.2 Image size

The IFS is loaded into RAM in its entirety at boot. Files that enter the image through a directory deployment increase memory use and load time without appearing in the buildfile.

Observed case: an IFS grew by 12 MB between two builds with identical buildfile and identical sources. The cause was a `.git` directory inside a deployed source directory, whose content had been obtained by cloning a repository. Boot time increased measurably.

### 3.3 Content audit

Every file in the IFS is accessible to processes on the target. A directory deployment may include development scripts, build logs containing host paths and user names, debug symbols, or test configuration with credentials. A complete list of target files, with a justification for each, cannot be derived from the buildfile and requires inspection of the host directory at build time.

### 3.4 File attributes

Attributes on an individual deployment apply to that file:

```
[uid=0 gid=0 perms=0644] /etc/config/network.conf = output/config/network.conf
[uid=0 gid=0 perms=0600] /etc/config/secrets.conf = output/config/secrets.conf
```

Attributes on a `[type=dir]` statement apply to the directory entry. Files inside the directory receive default attributes. A security model that depends on per-file permissions is not expressed by such a statement.

A related behaviour concerns undefined macros and variables in attributes. Given:

```
[uid=MY_UID gid=${MY_GID}] /myfile = {
}
```

with neither `MY_UID` nor `MY_GID` defined, `mkifs` completes without a diagnostic:

```
  42fca0        0     ----     ----     myfile=/tmp/mkxfs.eAcQ5X (4294967295)
```

and the file is owned by uid 0 and gid 0 on the target:

```
Welcome to QNX OS 8.0!
# ls -la myfile
-rw-r--r--  1 0 0 0 2026-02-18 22:30 myfile
```

### 3.5 Dependencies between images

Systems commonly use an IFS for early boot and an EFS or a network file system for the remainder. A file that enters the IFS through a directory deployment, for example `/etc/config/startup.sh`, may reference a library such as `/opt/lib/libfoo.so` that is only available once the EFS is mounted. When files are listed individually, this dependency is visible during review of the buildfile. When they are deployed as a directory, it is not.

### 3.6 Verification in CI

A CI job that runs `mkifs` succeeds as long as `mkifs` exits with status 0. Additional, missing or incorrect files in a deployed directory do not change that status. The job therefore verifies that the image was built, not that its content is correct.

## 4. Reasons for use

Three reasons are commonly found:

1. **Effort.** One statement replaces many. Files added to the directory reach the target without a change to the buildfile.
2. **Legacy.** The statement predates the current team and has not caused an attributed failure.
3. **Tooling.** Until recently no static analysis of QNX buildfiles was available, so the pattern could not be detected automatically.

## 5. Detection

A deployment copies a directory in either of the following cases:

1. The attribute section contains `type=dir` and the statement has a source path.
2. The attribute section does not contain `type=dir`, and the source path refers to a directory on the host.

Case 2 cannot be decided from the buildfile alone; it requires the build host's file system.

A `type=dir` statement without a source path creates an empty directory and is not affected:

```
# empty directory
[type=dir] /var/run

# empty directory with explicit attributes
[type=dir uid=0 gid=0 perms=0755] /var/log

# directory deployment (case 1)
[type=dir] /etc = /home/build/config

# directory deployment (case 2) if ${STAGE_DIR}/plugins is a directory
[uid=0 gid=0 perms=0755] /opt/plugins = ${STAGE_DIR}/plugins
```

In the last statement the source path also depends on the build environment through `${STAGE_DIR}`.

## 6. Alternatives

### 6.1 Explicit deployments

Each file is listed with its attributes:

```
[uid=0 gid=0 perms=0644] /etc/network.conf = /home/build/config/network.conf
[uid=0 gid=0 perms=0644] /etc/system.conf = /home/build/config/system.conf
[uid=0 gid=0 perms=0600] /etc/auth.conf = /home/build/config/auth.conf
```

Adding a file to the image then requires a change to the buildfile, which is subject to review and recorded in version control.

### 6.2 Generated lists

For directories with many files, a build step can scan the directory and emit the deployment statements. The generated list is deterministic and can be compared between builds. Placing it in a separate fragment, included or concatenated into the main buildfile, keeps the hand-written part separate from the generated part.

### 6.3 Validator output

The `standalone-validator` example of [qnx-buildfile-lang](https://github.com/gvergine/qnx-buildfile-lang) reports directory deployments and prints the equivalent per-file statements, which can serve as the initial version of an explicit list:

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

## 7. Validation sequence for buildfiles

Directory deployments are one of several classes of buildfile defects. Others include misspelled attribute names, attribute values of the wrong type, duplicate target paths and undefined variables. The following sequence detects them before `mkifs` runs:

1. **Parsing.** Syntax errors: unclosed brackets, malformed attribute sections, missing paths.
2. **Variable substitution.** `${VAR}` references are replaced with values from the environment. Checks on paths are only meaningful after substitution. Undefined variables are reported at this step (see the attribute behaviour in 3.4).
3. **Attribute checks.** Attribute names must be known to `mkifs`. Values must have the expected type: `perms` octal, `uid` and `gid` numeric, `type` one of `file`, `dir`, `link`, `fifo`. This detects, for example, `[perm=0755]` and `[tpye=link]`.
4. **Duplicate target paths.** Two statements with the same target path, of which only one takes effect.
5. **Directory deployments**, as defined in section 5.
6. **Project rules.** Constraints specific to a project, for example the location of binaries, prohibited permissions or reserved paths.

qnx-buildfile-lang implements step 6 through validator classes loaded from a JAR. The following example reports world-writable permissions:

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

The JAR is passed to the validator with `-c` and its checks run together with the standard ones.

## 8. CI integration

The sequence runs as a single command, placed before `mkifs`:

```bash
java -jar standalone-validator.jar \
    --strict-vars \
    -W \
    -c my-project-validator.jar \
    -r validation-report.txt \
    src/ifs/*.build
```

| Option | Effect |
| --- | --- |
| `--strict-vars` | Undefined variables are errors |
| `-W` | Warnings are treated as errors |
| `-c` | Loads project-specific validators |
| `-r` | Writes a report for archiving |

The exit status is 0 on success and 1 on any failure.

## 9. Editor integration

The VS Code and Eclipse plugins of qnx-buildfile-lang run the same checks during editing: unknown attribute names with suggested corrections, duplicate paths, completion of attribute names and values, an outline of the file, and syntax highlighting. The VS Code extension uses the Language Server Protocol. The directory deployment check is enabled by setting `qnx-buildfile-lang.customValidatorJarPath` to the validator JAR.

![VS Code extension](vscode_plugin.gif)

---

*Giovanni Vergine is a PM working on automotive embedded systems.*

*[qnx-buildfile-lang](https://github.com/gvergine/qnx-buildfile-lang): parser, validator and editor support for QNX buildfiles, distributed as a VS Code extension, an Eclipse plugin, a CLI and a Java library on [Maven Central](https://central.sonatype.com/search?q=qnx.buildfile.lang). Listed on the [QNX Community Projects](https://gitlab.com/qnx/projects) page.*
