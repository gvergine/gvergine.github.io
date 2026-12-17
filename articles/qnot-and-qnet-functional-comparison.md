---
layout: post
title: "qnot and Qnet: a functional comparison on QNX 8"
description: "Which functions of Qnet, the native network of QNX 7.1, qnot provides on QNX 8 in user space, which it does not, and why."
date: 2026-12-12
author: Giovanni Vergine and Claude
tags: [qnx, qnet, qnot, resource manager, distributed processing]
keywords: qnx 8 qnet replacement, qnx 8 /net, qnet discontinued, qnx distributed processing, qnx resource manager network
---

# qnot and Qnet: a functional comparison on QNX 8

**What replaces Qnet in QNX 8?** QNX 8 contains no replacement. For files, devices and the start of programs on other nodes, the independent open-source project qnot provides the path `/net/<node>/` again. A second network can protect from the failure of the first one. For `ConnectAttach()` to another node and for message queues there is no counterpart in qnot.

| Need from Qnet | With qnot |
| --- | --- |
| Files below `/net` | Yes |
| Devices, `devctl()`, `select()` on other nodes | Yes |
| Programs on other nodes (`on -f`) | Yes, `qnot-on` |
| Local users for remote users (`mapany`, `maproot`) | Yes, for each node, user and group |
| A second link if the first one fails | Yes, with SCTP |
| `ConnectAttach()` with a node descriptor | No |
| Message queues on other nodes | No |
| Encryption, authentication | Yes, TLS 1.3 with certificates. Qnet had neither |

## 1. Scope

qnot gives a QNX 8 node access to the files and devices of other QNX 8 nodes through the path `/net/<node>/`, as Qnet did in QNX 7.1 and earlier. It runs in user space as a resource manager and needs no change to most programs. The article describes version 0.8.0. Its use is described in [a separate article](/articles/using-qnot), and all options in the [manual](https://gvergine.github.io/qnot/).

![A snowball rolls over the serial consoles of four QNX 8 nodes, written by one node through /net](qnot-snowball.gif)

This article compares the functions of the two. It lists what qnot provides, what it does not, and for each missing function whether the cause lies in QNX 8 or in the design of qnot. The comparison is based on the QNX 7.1 documentation of Qnet and on the acceptance tests of qnot. No side-by-side comparison with Qnet was made.

## 2. Qnet in QNX 7.1

Qnet extended QNX message passing to other nodes of a local network. A client could reach a server on another node in two ways:

1. By path. The Qnet manager `lsm-qnet.so` registered `/net` and listed every node it knew. A path below `/net/node2/` was resolved on node2, so that `/net/node2/dev/ser1` was the serial port of node2.
2. By node descriptor. The first argument of `ConnectAttach()` was a node descriptor. With it, a client could connect to any channel of any process on another node, including channels without a path.

On these two mechanisms Qnet built further functions: process creation on other nodes, a global name service (`gns`, with the namespace `/dev/name/global`), delivery of events from a server to a client on another node, and quality-of-service policies over several network links. Qnet carried its packets directly over Ethernet, or encapsulated in IP. Node names were resolved automatically on the local segment, or through DNS or a file.

Qnet had no encryption. Its access control consisted of the user and group IDs carried with each message, with options to map incoming IDs (`mapany`, `maproot`).

## 3. Qnet in QNX 8

The QNX SDP 8.0 discontinuation notice lists Qnet as discontinued without an alternative. The stated reason is that the Qnet code was part of the io-pkt network stack, which QNX 8 replaced with io-sock.

The change also reaches the kernel. In QNX 8 the first parameter of `ConnectAttach()` is reserved, and the fields `nd` and `srcnd` of `struct _msg_info` are reserved as well. A process cannot express a connection to another node, and a server cannot see that a message came from one. Any replacement of Qnet on QNX 8 is therefore limited to what can be reached without node descriptors.

## 4. Approach of qnot

qnot uses the first mechanism only. Every node runs the daemon `qnotd`, which registers `/net` as a resource manager. A transport module finds other nodes by UDP multicast and carries messages between daemons. There are two: `qnot-tcp.so`, the default, uses TCP, and `qnot-sctp.so` uses SCTP over one or two networks.

When a program opens `/net/node2/tmp/log`, the local `qnotd` receives the connect message, sends it to the `qnotd` on node2, and that daemon opens `/tmp/log` on its node. From then on the two daemons forward every I/O message of the program to the server that owns the file, and the reply back to the program. The messages are forwarded as raw bytes. This is why `devctl()` commands of drivers work without qnot knowing them.

Anything that starts from a path therefore works. Anything that starts from a process ID and a channel ID does not, because the request never reaches a resource manager.

## 5. Comparison

| Function | Qnet (QNX 7.1) | qnot (QNX 8) |
| --- | --- | --- |
| Files and devices under `/net/<node>/` | Yes | Yes |
| `devctl()` on remote devices | Yes | Yes |
| `select()`, `poll()`, `ionotify()` on remote files | Yes | Yes |
| Signal interrupting a call blocked on another node | Yes | Yes |
| Server works at the priority of the remote client | Not compared | Yes, up to a limit set on each node |
| Automatic discovery of nodes on one segment | Yes | Yes, UDP multicast |
| Node names from DNS or a file | Yes | No |
| `ConnectAttach()` to any channel of another node | Yes | No |
| Services found with `name_open()` | Global namespace with `gns` | Only by path, `/net/node2/dev/name/local/...` |
| Process creation on another node | Yes | Yes, with `qnot-on`, without job control |
| Signals to processes of another node | Yes | Through `qnot-on` |
| Process information of another node | Yes | Yes, through `/net/<node>/proc` |
| Record locks with `fcntl()` and `lockf()` | Not compared | No (`ENOLCK`); `flock()` works |
| Message queues on other nodes | Partial: `mqueue` yes, `mq` no (6.4.1 documentation) | No |
| Shared memory between nodes | No | No |
| `mmap()` of a remote file, running a program from `/net` | Not compared | No |
| Booting a diskless node from another node's file system | Yes (6.4.1 documentation) | No |
| Several links | Yes, with the policies `loadbalance`, `preferred` and `exclusive` | Two links with SCTP, similar to `preferred` |
| Transport | Ethernet or IP | IP (TCP or SCTP, and UDP multicast) |
| Mapping of user IDs | `mapany`, `maproot` | Yes, for each node, user, group or security type |
| Groups, ACLs and security policy of the remote node | Not compared | Yes, as for a local user |
| Limits for each node: paths, programs | Not compared | Yes, `/etc/qnot.conf` |
| Nodes with different processor types, same byte order | Yes | Works in the tests, not a goal |
| Nodes with different byte order | Limited: servers set `RESMGR_FLAG_CROSS_ENDIAN`, libc swaps | No |
| Encryption, authentication | No | Yes, TLS 1.3 with certificates |

The Qnet column follows the QNX 7.1 documentation. Where a statement comes from the QNX 6.4.1 documentation, the text says so. The following sections explain the rows where the two differ.

### 5.1 Connections by node descriptor

This is the largest difference. Without a node descriptor in `ConnectAttach()`, a connection to another node does not exist for the kernel. A user-space process can only be reached on the path of a resource manager, and a resource manager only receives what was sent to its path. Servers that publish a path, which includes every driver and file system, are reachable. Servers that publish only a channel are not. A library loaded before libc could replace `ConnectAttach()` for selected programs and send their messages to a proxy on the other node. qnot does not do this.

`name_attach()` services are a partial case. They appear under `/dev/name/local/` of their node, so a client can open `/net/node2/dev/name/local/myservice` and exchange messages with the service. The global namespace of `gns` has no counterpart.

### 5.2 Processes on other nodes

Qnet could start processes on another node and deliver signals to them. qnot has `qnot-on`, which starts a program of another node, as `on -f` did in QNX 7.1: `qnot-on node2 pidin`. The program gets the arguments and the environment of `qnot-on`, runs as the local user that node2 gives to the caller, and uses its standard input, output and error through `/net`. `qnot-on` passes signals on and returns the exit status. The program has no controlling terminal, so a shell started this way works without job control.

`kill()` cannot reach another node. A process number read from `/net/node2/proc/` belongs to node2, and `kill()` with that number acts on a local process. `qnot-on node2 kill <pid>` runs the command `kill` on node2 as the local user of the caller, and so reaches the processes of this user. Process information is available, because `/proc` is a path: the entries under `/net/node2/proc/` can be read like those of the local `/proc`. The `-n` option of `pidin` is not present in QNX 8; `qnot-on node2 pidin` gives the same result.

### 5.3 Events of select(), poll() and ionotify()

Both provide these functions, in different ways. Qnet delivered the event of a server on one node to a client on another inside the kernel. In qnot the event of a program is valid only on the program's node, because the program registers it with its connection to the local `qnotd`. The local `qnotd` therefore keeps the event, a process of qnot on the remote node arms the server there with an event of its own, and a network message reports when that event fires. One wakeup costs one network message.

### 5.4 Memory mapping and inotify

`mmap()` of a remote file fails with `ENOSYS`. As the program loader maps executables and shared objects, a node cannot run a program from `/net`.

inotify does not work on remote files. On QNX 8 a file system sends its change events to the `fsevmgr` of its own node, and the inotify descriptor of a program is a connection to the `fsevmgr` of the program's node. Connecting the two would require qnot to take the role of `fsevmgr` for remote paths. `tail -F`, which polls, works; `tail -f` of toybox, which uses inotify, does not.

### 5.5 Byte order

In QNX 6.4.1, according to its documentation, Qnet supported limited communication between nodes of different byte order. A server declared support with `RESMGR_FLAG_CROSS_ENDIAN`, libc swapped the standard messages, and servers with their own `devctl()` commands had to swap those themselves. qnot forwards messages as raw bytes and requires the same byte order and word size on all nodes. In the tests, x86_64 and aarch64le nodes, which have the same byte order, worked together.

### 5.6 Transport and links

qnot uses IP only: UDP multicast for discovery and one connection in each direction between two nodes for messages, over TCP or SCTP. Long messages are split into blocks of 16 KiB, and blocks of a higher priority are sent first. The priorities have no effect in the network itself. The transport is a loadable module with a small interface, so a transport directly over Ethernet is possible, but it does not exist.

With the module for SCTP, two networks can connect the nodes. One carries the messages, and the other one takes over when the first one fails. A call then waits up to about two times the retransmission timeout, 0.2 s by default, and does not fail. This corresponds to the policy `preferred` of Qnet. The policy `loadbalance`, which distributes the traffic over all links, has no counterpart. [A separate article](/articles/qnot-redundant-links) describes the use of two links.

### 5.7 Users and security

Qnet neither encrypts nor authenticates, so it is suitable only for a trusted network. In qnot, each node proves its name with a certificate, and TLS 1.3 encrypts the messages. Who has access to the network can still interrupt the traffic.

The systems also differ in the rights of a request. In Qnet, the user and group IDs travelled with each message, with options to map incoming IDs. In qnot, the remote node has a file that gives each user of another node a local user. A process that runs as this user opens the file. The kernel and the servers on that node therefore check the mode, the supplementary groups, the ACLs and the security policy as for a local program, and a server that checks each message sees the local user. Without an entry in the file there is no access, and root of another node is root only if the file says so. `qnotd` gives up root after its start. [A separate article](/articles/qnot-security-model) describes this model and its limits.

## 6. Paths and failures

The paths of the two systems differ. According to the QNX 6.4.1 documentation, Qnet moved data between user buffers and network card buffers inside the kernel, without copies of the payload and without context switches. qnot passes each message through the daemons of both nodes and through TCP or SCTP. Since 0.4.0, qnot splits long messages into blocks, so that a short message waits only for the block that is being sent.

A call that is in progress when the link is lost fails with `EHOSTDOWN`, and the other node may or may not have executed it. qnot never executes a call twice. The acceptance tests `records` and `churn` stop nodes and cut links while programs write records and copy files, and check that no confirmed write is missing, none is executed twice and no copy is corrupted.

The tests run on QEMU nodes. Times in QEMU say little about real hardware, so this article gives none. `qnot-check` of the [manual](https://gvergine.github.io/qnot/measurements.html) measures calls on your own hardware.

## 7. Conclusion

qnot provides the part of Qnet that is reached through `/net`: files, devices, `devctl()`, `select()` and `poll()`, with the same commands and without changes to most programs. The part of Qnet that depended on node descriptors in the kernel, connections to arbitrary channels, is not possible with an unmodified `ConnectAttach()` on QNX 8. Process creation exists in a simpler form with `qnot-on`. A second link protects from the failure of a network, but does not add bandwidth. A remote `kill()` and name resolution beyond multicast are possible in principle and are not implemented.

## 8. References

- qnot: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0.
- QNX SDP 8.0, Component Discontinuation and Deprecation Notice, Networking: [qnx.com](https://www.qnx.com/developers/docs/relnotes8.0/com.qnx.doc.discontinuation_notice/topic/networking.html)
- QNX 7.1, `lsm-qnet.so`: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.utilities/topic/l/lsm-qnet.so.html)
- QNX 7.1, Quality of Service and multiple paths: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.prog/topic/qnet_QOSANDMULTIPATHS.html)
- QNX 6.4.1, Advanced Qnet topics: [qnx.com](https://developers.qnx.com/developers/docs/6.4.1/neutrino/prog/adv_qnet_topics.html)
- QNX 7.1, `gns`: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.utilities/topic/g/gns.html)
- QNX 8.0, `ionotify()`: [qnx.com](https://www.qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.lib_ref/topic/i/ionotify.html)

---

*Giovanni Vergine is a PM working on automotive embedded systems. Claude is an AI model made by Anthropic.*
