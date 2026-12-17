---
layout: post
title: "Using qnot: files, devices and processes of other QNX 8 nodes"
description: "A walk through qnot on four QEMU nodes: setting up the nodes, reading and copying files, using remote devices, losing a node, and adding qnot to an image."
date: 2026-12-12
author: Giovanni Vergine and Claude
tags: [qnx, qnot, qnet, qemu, networking]
keywords: qnot tutorial, qnx 8 /net, qnx remote file access, qnx 8 qnet alternative, qnx qemu network
---

# Using qnot: files, devices and processes of other QNX 8 nodes

qnot makes the files and devices of other QNX 8 nodes available under `/net/<node>/`. This article goes through its use step by step on four virtual nodes, from the first `ls /net` to the loss of a node, and ends with what is needed to add qnot to an existing image. The functions that qnot does not provide, compared with Qnet, are described in [a separate article](/articles/qnot-and-qnet-functional-comparison).

![A snowball rolls over the serial consoles of four QNX 8 nodes, written by one node through /net](qnot-snowball.gif)

The recording shows the consoles of four QEMU nodes. The script [`snowball.sh`](https://github.com/gvergine/qnot/blob/master/tests/qnx/snowball.sh) runs on node1 only. It moves the file `/tmp/snowball` from node to node, adds 1 MiB on each, and draws the ball on `/net/<node>/dev/ser1`.

## What is needed

- QNX SDP 8.0 and CMake 3.21 or later, to build qnot and the image.
- QEMU, and KVM for x86_64 nodes. Each node needs 1 GB of memory, so four nodes need 4 GB.
- Python 3, only for the automated tests.

All nodes of one network must have the same byte order and word size, and the same version of qnot.

## Four nodes on one computer

qnot contains a test image and a script that starts nodes in QEMU. The commands in this article need the image of qnot 0.8.0 or later. Its configuration file lets every node do everything on the others, which is suitable only for a laboratory. Build qnot, install it into the source tree, and make the image:

```sh
source ~/qnx800/qnxsdp-env.sh
cmake --preset qnx-x86_64
cmake --build build/qnx-x86_64
cmake --install build/qnx-x86_64
mkifs -r install tests/lab/buildfiles/x86_64.ifs.build install/x86_64.ifs
```

Nodes prove their names with certificates. All nodes start the same image, so each one gets a small disk with its own key and certificate. The script `certs.sh` makes them for tests:

```sh
tests/lab/certs.sh install/certs
for n in 1 2 3 4; do
    cat > install/node$n.build <<END
[num_sectors=65536]
[perms=0600] /tls/node.key=install/certs/node$n.key
[perms=0644] /tls/node.crt=install/certs/node$n.crt
[perms=0644] /tls/ca.crt=install/certs/ca.crt
END
    mkqnx6fsimg install/node$n.build install/node$n.qnx6
done
```

Start four nodes, each in its own terminal:

```sh
tests/lab/run_x86.sh 1 install/x86_64.ifs install/node1.qnx6
tests/lab/run_x86.sh 2 install/x86_64.ifs install/node2.qnx6
tests/lab/run_x86.sh 3 install/x86_64.ifs install/node3.qnx6
tests/lab/run_x86.sh 4 install/x86_64.ifs install/node4.qnx6
```

The number selects the node name and the address: node 1 is `node1` with 10.0.0.1, node 2 is `node2` with 10.0.0.2, and so on. All nodes share one virtual network segment, and each terminal shows the serial console of one node. The image starts `qnotd` at the end of its startup script.

Some examples below create directories, links and FIFOs. `/tmp` in the test image is shared memory and holds only plain files, so they use the disk. The image mounts it read-only on `/config`, where `qnotd` reads the key at its start. On node2, mount it again with write access on `/data`:

```sh
umount /config
mount -t qnx6 /dev/hd0 /data
```

## The first look

On node1:

```
# ls /net
node1  node2  node3  node4
```

Each node announces itself once per second, and the list fills within about one second of the start of a node. `node1` is the node itself; a path below `/net/node1/` leads to the local path.

Each entry is the root of that node: `ls /net/node2` lists the root directory of node2.

## Files

Remote files are used with the same commands as local ones:

```sh
cat /net/node2/etc/hosts
ls -l /net/node3/tmp/
cd /net/node2/tmp
```

A copy between two other nodes passes through the node that runs the command. The following commands, run on node1, create a file on node2 and copy it to node4:

```sh
dd if=/dev/urandom of=/net/node2/tmp/big bs=1048576 count=2
cp /net/node2/tmp/big /net/node4/tmp/big
```

Names can be created, changed and removed on other nodes:

```sh
mkdir /net/node2/data/work
ln -s done /net/node2/data/latest
mv /net/node2/data/work /net/node2/data/done
rm -r /net/node2/data/done /net/node2/data/latest
```

A rename within one node is a rename on that node. A rename from one node to another fails with `EXDEV`, as between two file systems, and `mv` then copies and removes the file.

Owners, modes and times are those of the remote node. On aarch64le QEMU nodes, which have no clock source, times start in 1970, also as seen from other nodes.

## Devices

A device path on another node is the device of that node. The following command writes a line to the serial console of node2, where it appears in the terminal of node2:

```sh
echo "hello from node1" > /net/node2/dev/ser1
```

`devctl()` commands are forwarded unchanged, so a program on node1 can read the terminal settings of `/net/node2/dev/ser1` with `tcgetattr()` as if the port were local.

A read waits on the remote node as it would locally. Create a FIFO on node2 and read it from node1:

```sh
# on node1
mkfifo /net/node2/data/pipe
cat /net/node2/data/pipe
```

```sh
# on node2
echo "data for node1" > /data/pipe
```

`cat` on node1 prints the line. A signal ends such a wait; Ctrl-C on node1 interrupts the read on node2.

## Waiting on several nodes

`select()`, `poll()` and `ionotify()` work on remote files, and one call can wait for files on several nodes and local files together. Programs need no change for this.

`tail -F /net/node2/tmp/log` follows a file on another node: toybox `tail -F` reads the file again at intervals, and new lines appear within about one second. `tail -f` does not work on remote files, because toybox uses inotify for it, and inotify only sees changes on the local node.

## Processes of other nodes

`/proc` of another node is a path like any other. The command line of a process on node2:

```sh
cat /net/node2/proc/1/cmdline
```

A short loop lists the processes of all nodes, with the node name in the first column:

```sh
for n in /net/*; do
  for p in $n/proc/[0-9]*; do
    echo "${n##*/} ${p##*/} $(tr '\0' ' ' < $p/cmdline)"
  done
done
```

The images use secure procfs, so other processes' entries are visible to root only. A process number read from `/net/node2/proc/` belongs to node2: `kill()` with that number acts on a process of the local node.

## Programs on other nodes

`qnot-on` starts a program of another node, as `on -f` did in QNX 7.1:

```sh
qnot-on node2 pidin
qnot-on node2 cat /etc/hosts | grep node1
qnot-on -d /tmp node2 ksh
```

The program is found through `PATH` on the other node and gets the arguments and the environment of `qnot-on`. Its user is the one that the other node gives to the user of `qnot-on`, and the other node must allow programs, see [Users and rights](#users-and-rights). It starts in the directory with the same path, or in the one given with `-d`. Its standard input, output and error are those of `qnot-on`, so pipes and redirections work as with a local program. Ctrl-C ends it, and `qnot-on` returns its exit status, or 255 if the other node is lost. The program has no controlling terminal, so a shell started this way has no job control.

## Priorities

A call on another node runs at the priority of the program, as on the local node. A program that copies in the background and one that needs a quick answer can therefore share the network:

```sh
on -p 8 cp /net/node2/tmp/big /net/node4/tmp/big
on -p 30 cat /net/node2/etc/hosts
```

`qnotd` sends long messages in blocks of 16 KiB, those of the highest priority first. Programs of the same priority take turns, so a short call does not wait for the end of a long write. Each node limits the priority that others can use, with the option `-p` of `qnotd` (default 63, the highest priority of programs without special rights).

## When a node goes away

Stop node3 by closing its QEMU window. Within three seconds node3 disappears from `/net` on the other nodes. A call that was waiting for node3 fails with `EHOSTDOWN` ("Host is down"), and so does every later call on a file that was open on node3, also after node3 returns. Files have to be opened again.

`EHOSTDOWN` does not tell whether node3 executed the call before the link was lost. A `write()` may have reached the file or not. qnot never executes a call twice, so a program can check before it repeats a failed write, for example with the file size. It should check after node3 is back in `/net`: if the link returns quickly, node3 can still execute the call shortly after the error.

Start node3 again. It appears in `/net` within about one second of `qnotd` starting on it.

One effect concerns `cp`. The `cp` of toybox, which the images contain, treats a read error as the end of the file and exits with status 0. If the source node is lost during a copy, `cp` leaves a shortened file and reports no error, although `qnotd` returned `EHOSTDOWN` to it. A copy over the network should be checked, for example by comparing sizes or checksums.

## Two networks

If only the network has failed and node3 still works, a second network avoids the loss. With the module for SCTP, `qnotd` uses two interfaces:

```sh
qnotd -t sctp -o if=vtnet0+vtnet1 &
```

When the first network fails, the messages take the second one. A call then waits up to about 0.2 s with the default settings and does not fail, and open files stay open. All nodes must use the same module. [Redundant networks for QNX 8 nodes](/articles/qnot-redundant-links) describes this with an example for the QEMU nodes.

## Users and rights

Each node decides in its file `/etc/qnot.conf` what the others may do. Without an entry for a node, this node has no access. The following lines on node2 let the user 100 of node1 read and write below `/data`, as the local user 2001, and nothing else:

```
node node1
    allow rw /data
    map uid=100 to 2001:2001
```

The request is executed by a process that runs as user 2001. The system on node2 therefore checks modes, groups, access control lists and the security policy as for a local program. Other users of node1 get `EACCES`, and so does root: root of another node is root only with the line `map uid=0 to 0:0`. `qnot-on` needs the additional line `run`.

`qnotd` starts as root and then changes to a user without special rights. [The article on the security model](/articles/qnot-security-model) explains the details, and the manual contains [recipes](https://gvergine.github.io/qnot/recipes.html) for common cases.

The name of a node is verified. Each node has a private key and a certificate with its name, and the nodes accept only certificates of one common authority. TLS 1.3 encrypts the traffic between them. Three lines at the start of the file name the key, the certificate and the certificate of the authority. `qnotd` does not start without them, unless the file contains the line `insecure`, which turns this protection off for tests.

## Adding qnot to an image

An image needs three files from the qnot installation: the daemon, the transport module and `qnot-agent`, which executes the requests of other nodes. It also needs four libraries of the SDP, the configuration file, and the key and certificates of the node. `qnot-on` is needed only on nodes from which programs are started on other nodes:

```
[perms=0755] /usr/sbin/qnotd=qnotd
[perms=0755] /usr/sbin/qnot-agent=qnot-agent
/lib/dll/qnot-tcp.so=qnot-tcp.so
libsecpol.so.1
libslog2.so.1
libssl.so.3
libcrypto.so.3
[perms=0644] /etc/qnot.conf=qnot.conf
[uid=0 gid=0 perms=0600] /etc/qnot/node.key=node1.key
[uid=0 gid=0 perms=0644] /etc/qnot/node.crt=node1.crt
[uid=0 gid=0 perms=0644] /etc/qnot/ca.crt=ca.crt
[perms=0755] /usr/bin/qnot-on=qnot-on
```

`slogger2` and `io-sock` must be running, and the network interface must have an IPv4 address and a unique host name before `qnotd` starts, because the host name becomes the node name. Start `qnotd` from the startup script, with its full path, after the network is configured:

```
/usr/sbin/qnotd -o if=vtnet0 &
```

The [manual](https://gvergine.github.io/qnot/certificates.html) shows how to make the key and the certificates with `openssl`. Certificates have dates, so the clock of the node must be right before `qnotd` starts. For nodes without a clock there is the line `tls dates ignore`.

The startup script does not search `/usr/sbin`, hence the full path. If `qnotd` is started from an interactive shell in the background, another node cannot read the terminal of that shell: the read fails with `EIO`. With `qnotd` started from the startup script, the read works.

The main options are `-n` for a node name other than the host name and `-o` for the options of the transport: `if=` for the interface, `group=` and `port=` for the multicast group and UDP port of the announcements (default 239.255.42.1, port 7790), and `tport=` for the TCP or SCTP port of the messages (default 7791, equal on all nodes). The option `-t sctp` selects the module `qnot-sctp.so`, which must then be in `/lib/dll` in place of `qnot-tcp.so`. All nodes need the same version of qnot and the same module. The [manual](https://gvergine.github.io/qnot/) describes all options, and `use qnotd`, `use qnot-tcp.so`, `use qnot-sctp.so` and `use qnot-on` print them on the target. `tests/lab/buildfiles/` contains a complete image for each architecture.

## When /net stays empty

If `ls /net` shows only the node itself:

1. Check the interface. Without `if=`, the transport module takes the first interface with an IPv4 address other than loopback, which is not always the intended one.
2. Check that all nodes use the same multicast group and ports.
3. Check that the network between the nodes passes multicast. Some switches and virtual networks do not.
4. Check that all nodes run the same version of qnot (`qnotd -V`) with the same module (`-t`), and that the node names differ. Each node needs a unique name, taken from the host name unless `-n` is given.
5. Look for the word `refused` in the messages of both nodes. A node whose certificate is not accepted does not appear, and the message gives the reason.
6. Read the other messages of `qnotd`. It writes them to `slogger2`, and `slog2info -b qnotd` shows them. They report each node that it finds or loses. The test image shows them on the console. The option `-v` adds details, such as announcements that could not be sent.

## What does not work

Running a program from `/net` (it needs `mmap()`), inotify on remote files, record locks with `fcntl()` and `lockf()` (they fail with `ENOLCK`; `flock()` works), job control on a terminal of another node, connections to processes by process and channel ID, `kill()` on processes of other nodes (`qnot-on node2 kill <pid>` runs `kill` there instead), and message queues, semaphores and sockets of other nodes. One read or write transfers at most 1 MiB at a time. The [comparison with Qnet](/articles/qnot-and-qnet-functional-comparison) explains these limits.

## Availability

Source: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0. Building requires the QNX SDP, so the repository contains source only.

---

*Giovanni Vergine is a PM working on automotive embedded systems. Claude is an AI model made by Anthropic.*
