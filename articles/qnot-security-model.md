---
layout: post
title: "The security model of qnot: remote access to QNX 8 nodes with local rights"
description: "How qnot decides what a program on one QNX 8 node may do on another: local users for remote ones, a process per user, certificates for nodes, security policies, and what the model does not protect."
date: 2026-12-14
author: Giovanni Vergine
tags: [qnx, qnot, security, secpol, resource manager]
keywords: qnx 8 security policy, secpol resource manager, qnot security, qnet security, qnx remote access permissions, qnx privilege separation
---

# The security model of qnot: remote access to QNX 8 nodes with local rights

## 1. Scope

[qnot](https://github.com/gvergine/qnot) gives programs on a QNX 8 node access to the files and devices of other nodes through the path `/net/<node>/`. This raises two questions that a local file system does not have: which node sends a request, and whose rights does the request have?

This article describes the answers of qnot as its repository has them after version 0.7.0; they will be part of 0.8.0. Certificates and TLS answer the first question, and local users the second one. Section 10 lists what is not protected.

Earlier versions worked differently. Up to 0.5.0 a node could not prove its name, and the traffic was not encrypted. In 0.4.0 the daemon ran as root and compared the uid and gid of the program with the owner and the mode of a file itself. It did not know supplementary groups, access control lists or security policies, and each of these would have needed another imitation of a check that the system already has.

## 2. What is to be protected

A node is called the *serving* node when it executes a request, and the *client* node when one of its programs makes the request. Each node has both roles. The model protects the serving node.

| Source of an unwanted request | Addressed by the model |
| --- | --- |
| A program on the client node that has fewer rights than it tries to use | yes |
| A program on the client node that is root there | yes, root there is not root here |
| Another computer that claims the name of a node | yes, it has no certificate with this name |
| Somebody who reads or changes the traffic | yes |
| A client node that is configured for one task and tries another one | yes |
| A client node that does not follow the protocol | partly: its requests still have only the rights of its entry |
| Somebody who interrupts the traffic | no |

## 3. The principle: the system decides

A request is executed by a process that has the rights of a local user, and by nothing else. The kernel and the servers on the node check this process as they check every other one.

![The way of a request from the program to the server, with the boundary between the nodes](qnot-security-request.svg)

- On the client node, the daemon `qnotd` receives the request. It reads the user of the program from the kernel, so a program without root cannot claim to be another user.
- On the serving node, `qnotd` receives the request and looks up the local user. It does not execute the request.
- A process `qnot-agent` that runs as this local user executes it.

The checks for the mode, the groups, the access control lists and the security policy are therefore not those of qnot. They apply also to a server that checks each message and not only the open, because the server sees the local user and not root.

There is one agent for each pair of client node and local user. Agents of different users do not share open files.

## 4. From a remote user to a local user

User numbers have a meaning only on one node. User 1000 of one node can be an operator and user 1000 of another one a driver. The serving node therefore has a file that gives each remote user a local one:

```
node panel
    allow r   /dev/speed
    allow rw  /data/exchange
    map uid=1000 to 2002:2002 groups 3000
    map gid=50   to 2001:2001
```

The rules are strict by default:

- A node without an entry has no access, and neither has a user without a line.
- Root of another node is an ordinary user. It is root only if a line says `map uid=0 to 0:0`.
- `map any same` keeps the numbers of the other node. It exists for laboratories in which all nodes have the same users, and it never applies to root.

The `allow` lines limit the paths. They are a second barrier and not the first one. An agent resolves symbolic links before it compares a path with the list, but somebody who can change links in an allowed directory can replace one between this check and the use of the path. qnot does not close this gap. The rights of the local user have no such gap, so the choice of this user is what matters.

## 5. The name of a node

The rights of a request depend on the name of its node, so this name must be proved. Each node has a private key and a certificate with its name. A certificate authority (CA) of the operator signs the certificates, and its own key is not on any node.

- Two nodes check each other before one appears in `/net` of the other: the signature of the CA, the dates, a list of revoked certificates if there is one, and the name. The name in the certificate must be the one that the node announces. A node with a valid certificate can therefore not take the name of another one.
- TLS 1.3 encrypts all messages. A changed, repeated or missing part ends the session, and nothing of it is executed.
- The keys of a session are new for each session and change during it. Who copies the traffic and steals the key of a node later cannot read the copy.
- TLS works above the transport module and not in it. It therefore works in the same way with the modules for TCP and SCTP, and a module for another medium needs no encryption of its own.

`qnotd` does not start without a key, unless the file contains the line `insecure`. This is a deliberate choice: a forgotten key leads to an error and not to an open node.

QNX nodes often have no clock that runs without power, and then every certificate seems to be not valid yet. The line `tls dates ignore` turns the check of the dates off for such a node. Its certificates then never end, and only a list can revoke them.

## 6. The rights of the daemon

`qnotd` has contact with the network. An error in its code is therefore the most dangerous one. It starts as root, because it must attach `/net`, and then gives root up.

![The rights of qnotd before and after the change of its user](qnot-security-rights.svg)

After the change, `qnotd` is an ordinary user with the following additional rights, each limited to certain values by `procmgr_ability()`:

| Right | Limited to |
| --- | --- |
| Start a process as another user and group | The users and groups in the file, and one user without rights for `qnot-on` |
| Set supplementary groups | The groups in the file |
| Send a signal to another user's process | `SIGPIPE` |
| Use a priority above 63 | Only if an option asks for it |

The agents do not inherit these rights. Root cannot be regained, and a right for another value cannot be added.

Somebody who takes control of `qnotd` can thus start processes as every user that the file lists, and can read and change all that passes through `qnotd`. They cannot become root, unless the file lists root. Each line of the file is for this reason also a statement about this case, and a file with `map any same` gives away more than one with two users.

The transport module starts before the change. For a short time at the start, its code receives messages from the network as root. `qnotd` accepts no node in this time. With a security policy, `qnotd` can start without root, and the interval does not exist.

## 7. Programs on other nodes

The command `qnot-on` starts a program on another node. The serving node must allow this with a line of its own, `run`. The program has the local user of the `map` line.

The program uses the standard input, output and error of `qnot-on`. It must therefore open three descriptors on the node of `qnot-on`, in the opposite direction. These descriptors need no line in the file of that node, and so need another protection:

- `qnotd` gives each one a random number of 64 bits.
- A number is valid only for the node on which the program runs, only once, and only as long as `qnot-on` runs.
- The agent that passes on the descriptors runs as a user without other rights.

## 8. Security policies

A QNX security policy gives types to processes and describes what each type may do. The types also limit a process that runs as root. qnot works without a policy. With one, the policy has the last word:

![The types of the example policy and the connections that it allows](qnot-security-types.svg)

- `qnotd` can have a type of its own and can start without root. The policy then lists the users, groups and types that it can give to an agent.
- An agent gets a type from its `map` line. A server with a type that the policy does not open to this agent cannot be reached, whatever the modes of the files say.
- A program needs a type that may connect to `qnotd`. The policy can so decide which programs can use `/net` at all. A `mount_point` rule can also set the owner, the mode and the access control list of `/net`.
- The name of the program's type travels with the request, and a line such as `map type=hmi_t to ...` can select it. Names are used because two policies can give different numbers to the same type.

The repository contains an [example policy](https://github.com/gvergine/qnot/blob/master/examples/qnot.policy).

## 9. Tests

The acceptance tests run on QEMU nodes. The following ones concern the model.

**Escape.** A library that is loaded into `qnotd` and into its agents tries to get more rights from the inside: `setuid(0)`, `setgid(0)`, starting a process as root, as a user or with a group that the file does not list, adding rights, using a higher priority, mapping physical memory and opening a file of root. With a policy it also tries to change its type. All attempts fail, with and without a policy.

**A hostile node.** A test program speaks the protocol without `qnotd`. It opens a path for reading and sends messages that no `qnotd` sends. On QNX, a file descriptor is a connection to a server, and for files such as those in `/proc` the server is the process manager, which also starts processes and maps memory. An early version of the agent passed all 262 tested messages on. It now refuses these types, and none of the 262 reaches a server.

**Forgery.** A computer without a certificate learns the instance of a node from its announcement. It then announces that the node stopped, restarted and moved, and connects to another node in its name, while that node calls the first one. No call fails, and the session goes on. A second test blocks all announcements with a packet filter: the sessions go on, and a node that is switched off is still lost.

**Wrong certificates.** Test programs act as nodes with a certificate of another node, of another CA, with the name in the wrong field, before and after its dates, or in the list of revoked certificates. Each one is refused with a message that names the reason.

**A computer in the middle.** A test program passes the traffic between two nodes on and changes, repeats, removes and exchanges parts of it, while programs write records. No record is missing after its write was confirmed, and none is written twice or changed.

**Random data.** Random and damaged data arrive before, during and after the handshake. `qnotd` continues to run and needs no more memory afterwards. This test found two faults before the release, both of which made `qnotd` use memory without a limit.

**Comparison.** The same calls run on a local path and on a remote one, as another user, with different modes, owners, groups and access control lists. The results, including `errno`, must be the same. They do not differ.

**Policy.** With the example policy, a program reaches files and devices on another node, and does not reach a server whose type the agent may not connect to.

These tests show that the listed attempts fail. They do not show that no other attempt succeeds, and nobody outside of the project has examined the code for security.

## 10. What the model does not protect

- **A stolen key.** Who has the key of a node is this node for the others, until they have a list that revokes its certificate. Who has the key of the CA can be every node.
- **The user in a request is a statement of the client node.** Who controls this node, or speaks the protocol, can send any number. The limit is then what the entry of the node gives to any of its users.
- **Availability.** Who has access to the network can stop the traffic. Announcements are not protected, so forged ones can keep a node from starting a session for as long as the attack lasts. Up to version 0.7.0 they could also end a session that existed, and nodes lost each other when announcements did not arrive. Since the changes after 0.7.0 a node ignores them in a session in which the other node has proved its name, and encrypted blocks of that node count as signs of life. Computers without a certificate can delay new sessions. A node limits the requests, the memory, the open files and the agents that one client node can occupy. It cannot prevent that a node uses these limits fully, or disturbs the network. [A second network](/articles/qnot-redundant-links) helps when a cable or a switch fails. It does not stop somebody who has access to both networks.
- **`devctl()` on a path that is only readable.** qnot does not know the meaning of a command, so it passes all on. The server of the device decides.
- **Processes of the same user.** They can influence each other. A local user for qnot should not be used for anything else.

## 11. Choosing a configuration

1. Give each node its own key, and keep the key of the CA away from the nodes.
2. Create a local user for each task of another node, without other uses.
3. Give this user the rights to the needed files and devices with groups or access control lists.
4. List only these paths, with `allow r` where reading is enough.
5. Do not map root, and use `map any same` only in a laboratory.
6. Leave out `run` if no programs have to be started.
7. Do not connect other computers to the network of the nodes without need.
8. If the system has a security policy, give a type to `qnotd` and to each agent.

## 12. Conclusion

qnot leaves the decision about a request to the system that owns the file. A remote user becomes a local one, a process with the rights of this user does the work, and the part that faces the network has few rights. Certificates prove which node sends a request, and TLS protects it on its way. Within the limits of section 10, this protects a node from programs and errors on other nodes and from other computers. It does not protect from an interruption of the network.

## 13. References

- qnot: [gvergine/qnot](https://github.com/gvergine/qnot), Apache-2.0.
- [Using qnot](/articles/using-qnot) and [qnot and Qnet](/articles/qnot-and-qnet-functional-comparison).
- QNX 8.0, System Security Guide: [qnx.com](https://www.qnx.com/developers/docs/8.0/com.qnx.doc.security.system/topic/manual/about.html)
- QNX 8.0, `procmgr_ability()`: [qnx.com](https://www.qnx.com/developers/docs/8.0/com.qnx.doc.neutrino.lib_ref/topic/p/procmgr_ability.html)

---

*Giovanni Vergine is a PM working on automotive embedded systems.*
