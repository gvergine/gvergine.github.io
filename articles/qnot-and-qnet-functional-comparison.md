---
layout: post
title: "qnot and Qnet: a functional comparison on QNX 8"
description: "Which functions of Qnet, the native network of QNX 7.1, qnot provides on QNX 8 in user space, which it does not, and why."
date: 2026-12-12
author: Giovanni Vergine
tags: [qnx, qnet, qnot, resource manager, distributed processing]
keywords: qnx 8 qnet replacement, qnx 8 /net, qnet discontinued, qnx distributed processing, qnx resource manager network
---

# qnot and Qnet: a functional comparison on QNX 8

## 1. Scope

qnot gives a QNX 8 node access to the files and devices of other QNX 8 nodes through the path `/net/<node>/`, as Qnet did in QNX 7.1 and earlier. It runs in user space as a resource manager and needs no change to programs. The article describes version 0.3.1. Its use is described in [a separate article](/articles/using-qnot).

![A snowball rolls over the serial consoles of four QNX 8 nodes, written by one node through /net](qnot-snowball.gif)

This article compares the functions of the two. It lists what qnot provides, what it does not, and for each missing function whether the cause lies in QNX 8 or in the design of qnot. The comparison is based on the QNX 7.1 documentation of Qnet and on the acceptance tests of qnot. Qnet itself was not available for a side-by-side measurement.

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

qnot uses the first mechanism only. Every node runs the daemon `qnotd`, which registers `/net` as a resource manager. A transport module, `qnot-tcp.so`, finds other nodes by UDP multicast and carries messages between daemons over TCP.

When a program opens `/net/node2/tmp/log`, the local `qnotd` receives the connect message, sends it to the `qnotd` on node2, and that daemon opens `/tmp/log` on its node. From then on the two daemons forward every I/O message of the program to the server that owns the file, and the reply back to the program. The messages are forwarded as raw bytes. This is why `devctl()` commands of drivers work without qnot knowing them.

Anything that starts from a path therefore works. Anything that starts from a process ID and a channel ID does not, because the request never reaches a resource manager.

## 5. Comparison

| Function | Qnet (QNX 7.1) | qnot (QNX 8) |
| --- | --- | --- |
| Files and devices under `/net/<node>/` | Yes | Yes |
| `devctl()` on remote devices | Yes | Yes |
| `select()`, `poll()`, `ionotify()` on remote files | Yes | Yes |
| Signal interrupting a call blocked on another node | Yes | Yes |
| Automatic discovery of nodes on one segment | Yes | Yes, UDP multicast |
| Node names from DNS or a file | Yes | No |
| `ConnectAttach()` to any channel of another node | Yes | No |
| Services found with `name_open()` | Global namespace with `gns` | Only by path, `/net/node2/dev/name/local/...` |
| Process creation on another node | Yes | Yes, with `qnot-on`, without job control |
| Signals to processes of another node | Yes | Through `qnot-on` |
| Process information of another node | Yes | Yes, through `/net/<node>/proc` |
| Record locks with `fcntl()` and `lockf()` | Not compared | No (`ENOLCK`); `flock()` works |
| Message queues on other nodes | Partial: `mqueue` yes, `mq` no | No |
| Shared memory between nodes | No | No |
| `mmap()` of a remote file, running a program from `/net` | Not compared | No |
| Booting a diskless node from another node's file system | Yes | No |
| Several links with QoS policies | Yes | No |
| Transport | Ethernet or IP | IP (TCP and UDP multicast) |
| Mapping of user IDs | `mapany`, `maproot` | No |
| Nodes with different processor types, same byte order | Yes | Works in the tests, not a goal |
| Nodes with different byte order | Limited: servers set `RESMGR_FLAG_CROSS_ENDIAN`, libc swaps | No |
| Encryption, authentication | No | No |

The following sections explain the rows where the two differ.

### 5.1 Connections by node descriptor

This is the largest difference, and qnot cannot close it. Without a node descriptor in `ConnectAttach()`, a connection to another node does not exist for the kernel. A user-space process can only be reached on the path of a resource manager, and a resource manager only receives what was sent to its path. Servers that publish a path, which includes every driver and file system, are reachable. Servers that publish only a channel are not.

`name_attach()` services are a partial case. They appear under `/dev/name/local/` of their node, so a client can open `/net/node2/dev/name/local/myservice` and exchange messages with the service. The global namespace of `gns` has no counterpart.

### 5.2 Processes on other nodes

Qnet could start processes on another node and deliver signals to them. qnot has `qnot-on`, which starts a program of another node, as `on -f` did in QNX 7.1: `qnot-on node2 pidin`. The program gets the arguments, environment, uid and gid of `qnot-on`, and uses its standard input, output and error through `/net`. `qnot-on` passes signals on and returns the exit status. The program has no controlling terminal, so a shell started this way works without job control.

`kill()` cannot reach another node. A process number read from `/net/node2/proc/` belongs to node2, and `kill()` with that number acts on a local process. `qnot-on node2 kill <pid>` runs the command `kill` on node2 with the uid of the caller, and so reaches processes that `qnot-on` did not start. Process information is available, because `/proc` is a path: the entries under `/net/node2/proc/` can be read like those of the local `/proc`. The `-n` option of `pidin` is not present in QNX 8; `qnot-on node2 pidin` gives the same result.

### 5.3 Events of select(), poll() and ionotify()

Both provide these functions, in different ways. Qnet delivered the event of a server on one node to a client on another inside the kernel. In qnot the event of a program is valid only on the program's node, because the program registers it with its connection to the local `qnotd`. The local `qnotd` therefore keeps the event, the remote `qnotd` arms the remote server with an event of its own, and a network message reports when that event fires. One wakeup costs one network message.

### 5.4 Memory mapping and inotify

`mmap()` of a remote file fails with `ENOSYS`. As the program loader maps executables and shared objects, a node cannot run a program from `/net`.

inotify does not work on remote files. On QNX 8 a file system sends its change events to the `fsevmgr` of its own node, and the inotify descriptor of a program is a connection to the `fsevmgr` of the program's node. Connecting the two would require qnot to take the role of `fsevmgr` for remote paths. `tail -F`, which polls, works; `tail -f` of toybox, which uses inotify, does not.

### 5.5 Byte order

In QNX 6.4.1, according to its documentation, Qnet supported limited communication between nodes of different byte order. A server declared support with `RESMGR_FLAG_CROSS_ENDIAN`, libc swapped the standard messages, and servers with their own `devctl()` commands had to swap those themselves. qnot forwards messages as raw bytes and requires the same byte order and word size on all nodes. In the tests, x86_64 and aarch64le nodes, which have the same byte order, worked together.

### 5.6 Transport and links

qnot uses IP only: UDP multicast for discovery and one TCP connection in each direction between two nodes for messages. The transport is a loadable module with a small interface, so a transport directly over Ethernet is possible, but it does not exist. Several links between two nodes, and the QoS policies of Qnet (`loadbalance`, `preferred`, `exclusive`), are not provided.

### 5.7 Users and security

Neither system encrypts or authenticates. The remote `qnotd` compares the uid and gid of the program with the owner and mode of the file before it opens a path, and ignores supplementary groups, ACLs and security policies. As `qnotd` runs as root, servers on the remote node see root as the client. A server that checks the credentials of each message, rather than at open, does not see the uid of the program. There is no mapping of user IDs. Both systems are suitable only for a trusted network.

## 6. Measurements

The tests ran on QEMU nodes on one computer, connected through a QEMU multicast socket. The figures describe the overhead of qnot over a virtual network and do not predict the performance on physical Ethernet.

The test `latency` measures 5000 `devctl()` calls without data on x86_64 nodes with KVM. It limits the TCP windows to 32 KiB, because the virtual network of QEMU drops packets with larger ones. Times in milliseconds:

| Case | 50 % | 99 % | 99.9 % | Longest |
| --- | --- | --- | --- | --- |
| Local call | 0.004 | 0.007 | 0.013 | 0.015 |
| Call on another node | 0.10 | 0.13 | 0.24 | 0.98 |
| The calling node also runs 8 busy programs | 0.72 | 0.82 | 1.6 | 1.7 |
| A third node moves 1 MiB blocks to the same server | 0.16 | 0.77 | 0.84 | 3.2 |
| The calling node also moves 1 MiB blocks | 0.54 | 14 | 20 | 23 |

The last row shows a property of the TCP transport: all messages from one node to another share one connection, so a short message waits behind a long one.

| Operation | Time |
| --- | --- |
| 32 MiB from node2 to node4, copied by node1 | 1.2 s |
| A new node lists all other nodes | within 1 s |
| A lost node is noticed | within 3.1 s |

On aarch64le nodes, which QEMU emulates, half of the calls take up to 1.3 ms, and 99 % up to 1.7 ms.

The paths of the two systems differ. Qnet moved data between user buffers and network card buffers inside the kernel, without copies of the payload and without context switches. qnot passes each message through the daemons of both nodes and through TCP. No comparison with Qnet on the same hardware was made.

A ten-minute test on five nodes interrupted nodes 93 times, by stopping them or by cutting their link, up to three at a time, while every node copied a 1 MiB file around all nodes it saw. Of 21 814 copies none was corrupted, and copies that were interrupted ended with an error. No call remained blocked, and no thread or file descriptor was leaked.

A call that is in progress when the link is lost fails with `EHOSTDOWN`, and the other node may or may not have executed it. qnot never executes a call twice. In a test, programs wrote 3.2 million records during 29 link cuts; 192 writes failed, 95 of them had been executed, no confirmed write was missing and none was executed twice.

## 7. Conclusion

qnot provides the part of Qnet that is reached through `/net`: files, devices, `devctl()`, `select()` and `poll()`, with the same commands and without changes to programs. The part of Qnet that depended on node descriptors in the kernel, connections to arbitrary channels, is not possible on QNX 8 in user space. Process creation exists in a simpler form with `qnot-on`. A remote `kill()`, several links and name resolution beyond multicast are possible in principle and are not implemented.

## 8. References

- qnot: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0.
- QNX SDP 8.0, Component Discontinuation and Deprecation Notice, Networking: [qnx.com](https://www.qnx.com/developers/docs/relnotes8.0/com.qnx.doc.discontinuation_notice/topic/networking.html)
- QNX 7.1, `lsm-qnet.so`: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.utilities/topic/l/lsm-qnet.so.html)
- QNX 7.1, Quality of Service and multiple paths: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.prog/topic/qnet_QOSANDMULTIPATHS.html)
- QNX 6.4.1, Advanced Qnet topics: [qnx.com](https://developers.qnx.com/developers/docs/6.4.1/neutrino/prog/adv_qnet_topics.html)
- QNX 7.1, `gns`: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.utilities/topic/g/gns.html)
- QNX 8.0, `ionotify()`: [qnx.com](https://www.qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.lib_ref/topic/i/ionotify.html)

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
