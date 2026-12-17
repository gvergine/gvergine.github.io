---
layout: post
title: "Redundant networks for QNX 8 nodes: qnot over SCTP with two links"
description: "How SCTP multihoming keeps files and devices of other QNX 8 nodes reachable when a network fails, how long the change takes, where this can be useful, and where it is not enough."
date: 2026-12-16
author: Giovanni Vergine and Claude
tags: [qnx, qnot, sctp, multihoming, redundancy]
keywords: qnx 8 redundant network, sctp multihoming qnx, qnx network failover, qnot sctp, qnet redundancy, qnx high availability
---

# Redundant networks for QNX 8 nodes: qnot over SCTP with two links

## 1. Scope

[qnot](https://github.com/gvergine/qnot) gives programs on a QNX 8 node access to the files and devices of other nodes through the path `/net/<node>/`. A device on another node is then only as reliable as the network between the two. A broken cable or a switch without power has the same effect as a failure of the node itself.

Since version 0.7.0, two separate networks can connect the nodes. If one fails, the other one takes over. This article describes how it works, what has been tested, and for which systems it could be useful. The tests ran on QEMU nodes. Nothing has been tested on real hardware yet, and the applications in section 6 are proposals.

## 2. What happens with one network

qnot notices the loss of a node after three seconds. Calls that wait for this node then fail with `EHOSTDOWN`, and files that were open on it have to be opened again. The program cannot know whether the other node executed the last call.

This is the right behaviour if the node has failed. If only a cable has failed, it is a high price: the node works, its devices work, and still each program has to handle an error, open its files again and find out what was done.

## 3. SCTP and multihoming

SCTP is a transport protocol next to TCP and UDP. Like TCP, it delivers data completely and in order. In addition, one connection can have several addresses at each end. This is called *multihoming*. SCTP was developed for telephone signalling, where a connection must survive the failure of a network.

![Two nodes with two network interfaces each, connected by two separate switches](qnot-redundant-links-topology.svg)

One link carries all messages. SCTP sends only small checks, called heartbeats, on the other one, so it knows whether that link works. The second link therefore adds reliability and no speed.

When a packet is not acknowledged in time, SCTP sends it again on the other link and continues there. It goes on checking the first link, and returns to it when it answers again.

![Time line of a failure: request, no answer for 100 ms, the same packet on the second link, reply](qnot-redundant-links-switch.svg)

The connection stays the same during this change. The encryption continues, open files stay open, and the daemon `qnotd` does not take part in it. Programs notice only that one call took longer.

SCTP is a part of `io-sock`, the network stack of QNX 8. No additional library or driver is needed. The default settings of SCTP, from RFC 9260, are made for long-distance networks: the first retransmission waits at least 1 s, and a path counts as failed only after several of them. qnot therefore sets shorter times and lets SCTP change after the first packet without an answer, as [RFC 7829](https://www.rfc-editor.org/rfc/rfc7829) permits.

## 4. Use

Each node needs two network interfaces with addresses in two different networks, and the module `qnot-sctp.so`. The daemon gets both interfaces, the preferred one first:

```sh
qnotd -t sctp -o if=vtnet0+vtnet1 &
```

The programs, their paths and the file `/etc/qnot.conf` stay the same. All nodes must use the same module: nodes with TCP and nodes with SCTP do not see each other. Nodes with one interface can work together with nodes that have two.

The option `rto=` sets how long SCTP waits for an answer before it uses the other link. The default is 100 ms. A shorter time makes the change faster. If it is too short, a slow answer looks like a failure, and packets are sent twice without need.

### Trying it in QEMU

The test image of qnot can start with two networks. Build the image and make the certificates as described in [Using qnot](/articles/using-qnot). The small disk of each node then gets one more file with the options of `qnotd`:

```sh
echo "-t sctp -o if=vtnet0+vtnet1" > install/qnotd.options
for n in 1 2; do
    cat > install/node$n.build <<END
[num_sectors=65536]
/qnotd.options=install/qnotd.options
[perms=0600] /tls/node.key=install/certs/node$n.key
[perms=0644] /tls/node.crt=install/certs/node$n.crt
[perms=0644] /tls/ca.crt=install/certs/ca.crt
END
    mkqnx6fsimg install/node$n.build install/node$n.qnx6
done
```

The last two arguments of the start script are the two virtual networks. Start each node in its own terminal:

```sh
tests/lab/run_x86.sh 1 install/x86_64.ifs install/node1.qnx6 230.0.0.1:1234 230.0.0.1:1235
tests/lab/run_x86.sh 2 install/x86_64.ifs install/node2.qnx6 230.0.0.1:1234 230.0.0.1:1235
```

The message `peer up` lists both addresses of the other node. Start a loop on node1 that writes to a file of node2:

```sh
i=0; while [ $i -lt 100 ]; do echo $i >> /net/node2/tmp/log; i=$((i+1)); sleep 0.1; done
```

While it runs, press Ctrl-A and then C in the terminal of node2. This opens the monitor of QEMU. The first command cuts the first link, and the second one restores it:

```
set_link net0 off
set_link net0 on
```

Ctrl-A and C lead back to the console. The loop ends without an error message.

## 5. Behaviour on failures

The acceptance test `links` cuts the virtual networks while one program makes a call every few milliseconds and others write records. It checks these cases:

| Event | Effect on the calls |
| --- | --- |
| The link in use fails | A call waits for the change of link. None fails |
| The other link fails | None |
| Both links fail for less than 3 s | A call waits until a link returns. None fails |
| Both links fail for longer | The node is lost: calls fail with `EHOSTDOWN`. It comes back when a link returns |

The wait for a change of link follows from the settings: up to two waits of `rto`, 100 ms by default, because the request and the reply may each need one. The test also checks that no confirmed record is missing and none is written twice.

**Known problem.** In one test on emulated aarch64le nodes, with one link and heavy traffic, a node declared two others lost for a moment, although the network worked. Later tests did not show it again, and the cause is not known.

## 6. Possible applications

A useful system has three properties: its functions are spread over several QNX nodes, a cable or a switch is a likely point of failure, and a pause of some tenths of a second does no harm.

### 6.1 Controllers in different places of a vehicle or machine

Sensors and actuators are connected to a controller nearby, and a central computer evaluates them. With qnot, the central computer opens the device on the other controller, for example `/net/front/dev/ser1`. Cables in vehicles and moving machines are exposed to vibration and wear. With a second cable on another way through the machine, the device stays reachable when one is damaged.

### 6.2 Operator panels

A panel shows values of a controller and sends commands to it. When the network fails, the panel usually has to show an error, although the machine works. With two networks the display stops for a moment and continues. Commands need special care: after `EHOSTDOWN` the panel does not know whether the last one was executed. Each avoided loss of a node also avoids this question.

### 6.3 Gateways and remote inputs and outputs

A small node in a cabinet offers serial ports or other devices to the rest of the system. An application on another node uses them by path. A second network protects the connection to the node. The wires from the node to the devices remain single.

### 6.4 Recording of data

One node collects the log files or measurements of the others. These transfers take long, so they are often affected when a link fails. A `cp` that is interrupted has to be repeated, and the `cp` of toybox does not even report the error. With two links the copy continues.

### 6.5 Maintenance during operation

A switch can be replaced or updated while the nodes continue to work on the other network. The administrator first checks that the second link works, and then disconnects the first one. qnot has no command that shows the state of each link, so this check needs other means, such as `ping` on both networks.

### 6.6 Together with a second node

Two links do not protect from the failure of a node. Where this matters, two nodes can offer the same service, and the program decides which one it uses:

```sh
cat /net/node2/dev/sensor || cat /net/node3/dev/sensor
```

Two links make this decision more reliable. With one network, a lost node may have failed, or only its cable. With two separate networks, `EHOSTDOWN` means more often that the node itself is gone. It is still no proof: both networks can fail at the same time. A system in which two nodes must never be active together needs an additional mechanism, and qnot has none.

## 7. Where it is not enough

- **Fast control loops.** A loop of 1 kHz cannot wait 0.1 s. Other methods send each packet on both networks at the same time, so that nothing has to be repeated: PRP and HSR (IEC 62439-3) for industrial Ethernet, and frame replication (IEEE 802.1CB) in time-sensitive networks. They need suitable hardware or drivers.
- **Safety functions.** qnot is not certified for any safety standard. A system must reach its safe state without it.
- **Common causes.** Two interfaces on one switch, two cables in one duct or two switches on one power supply fail together. The second link has value only if it is separate.
- **More speed.** One link is used at a time. The bandwidths do not add up.
- **More than two links,** or networks connected by routers. The announcements of the nodes do not pass a router.
- **Attacks.** TLS protects the messages on both links. Who has access to both networks can still interrupt them, and each additional network is one more place that has to be protected.

## 8. Comparison with Qnet

Qnet in QNX 7.1 also supported several links, with three policies. `preferred` used one link until it failed, `loadbalance` distributed the traffic over all links, and `exclusive` used one link only. qnot with two links corresponds to `preferred`. With one interface it behaves like `exclusive`. There is no counterpart to `loadbalance`. According to its documentation, Qnet needed a few seconds for the first change by default, and this time could be configured.

## 9. Choosing

| Situation | Choice |
| --- | --- |
| One network | `tcp`, the default, in qnot since 0.1.0 (12 December 2026); `sctp` since 0.7.0 (16 December 2026) |
| Two separate networks, pauses of 0.2 s are acceptable | `sctp` with two links |
| Two networks, no pause acceptable | PRP, HSR or IEEE 802.1CB below qnot or instead of it |
| The node itself can fail | Two nodes and a decision in the application, with one or two networks |

Before qnot with two links is used in a real system, the change should be measured there: pull each cable, switch off each switch, and look at the longest pause. The tests of section 5 ran on a virtual network.

## 10. References

- qnot: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0. Manual: [Two links between the nodes](https://gvergine.github.io/qnot/two-links.html).
- [Using qnot](/articles/using-qnot), [qnot and Qnet](/articles/qnot-and-qnet-functional-comparison) and [the security model](/articles/qnot-security-model).
- RFC 9260, Stream Control Transmission Protocol: [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9260)
- RFC 7829, SCTP-PF: A Quick Failover Algorithm: [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7829)
- IEC 62439-3, Parallel Redundancy Protocol and High-availability Seamless Redundancy: [iec.ch](https://webstore.iec.ch/en/publication/64423)
- IEEE 802.1CB, Frame Replication and Elimination for Reliability: [ieee802.org](https://1.ieee802.org/tsn/802-1cb/)
- QNX 7.1, Quality of Service and multiple paths: [qnx.com](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.prog/topic/qnet_QOSANDMULTIPATHS.html)

---

*Giovanni Vergine is a PM working on automotive embedded systems. Claude is an AI model made by Anthropic.*
