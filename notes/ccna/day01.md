# Day 1 · Network Devices
Date: 2026-11-23

## Recall sheet (memorize this)

### 30-second answer (say it out loud, no notes)
A computer network is a group of nodes that share resources.
End hosts, like PCs, phones and servers, send and receive data.
Network devices move or filter that data.
A switch connects end hosts in the same LAN.
A router connects different LANs, so it is what takes our traffic out to the Internet.
A firewall decides which traffic can come in or go out, based on rules.
A network firewall protects the whole network; a host-based firewall protects one device.
Using both gives an extra layer of defense.

### Quick recall (cover the right column)
| Question | Answer |
|---|---|
| What does a switch connect? | End hosts in the same LAN |
| What does a router connect? | Different LANs, including out to the Internet |
| Which usually has more ports? | A switch |
| Client vs server? | A client requests a service; a server provides it |
| Can one device be both a client and a server? | Yes, it depends on the situation |
| Is a PC an end host or a network device? | An end host |
| Is a switch an end host or a network device? | A network device |
| Network firewall vs host-based firewall? | Hardware that protects the whole network vs software that protects one host |
| What is an NGFW? | A firewall with more advanced filtering |
| Why use both kinds of firewall? | An extra layer of defense |

### Memory hooks
- Switch = inside one LAN (same room). Router = between LANs (between buildings, out to the Internet).
- Firewall = a security guard with a rule list.
- Client asks, server answers.

### Draw from memory
```
PC  ─┐
PC  ─┼── Switch ──── Router ──── Firewall ──── Internet
Srv ─┘  (one LAN)  (joins LANs) (filters traffic)
```
(A firewall can also sit in other places, e.g. inside the network.)

Done when: I can say the 30-second answer and answer every quick-recall question without looking.







## Key ideas (in my own words)
- The same device can be a client in one situation and a server in another.
- A switch connects end hosts within the same LAN. It cannot connect different LANs by itself.
- A router connects different LANs, so it is what sends our data out to the Internet. Routers have fewer ports than switches.
- A firewall decides which traffic can enter or leave, based on rules. A network firewall protects the whole network; a host-based firewall protects one device. Using both gives an extra layer of defense.

## Terms
| Term | One-line meaning |
|---|---|
| Computer network | A digital telecommunications network which allows nodes to share resources. |
| Node | Any device connected to a network, e.g. a PC, server, switch or router. |
| Cable | A physical connection that carries signals between two devices. |
| Interface / Port | The socket on a device where a cable plugs in. |
| End host / Endpoint | A device that sends or receives data, such as a PC, phone or server. |
| Network device | A device that moves or filters traffic between end hosts, such as a switch, router or firewall. |
| Client | A device that requests a service from a server. |
| Server | A device that provides services to clients and responds to their requests. |
| LAN | Local Area Network: a network in a small area, like a home or an office. |
| Switch | A device with many ports that connects end hosts in the same LAN. |
| Router | A device that connects different LANs and forwards data between them, including over the Internet. |
| Network firewall | A hardware device that monitors and controls traffic entering and leaving a network, based on configured rules. |
| Host-based firewall | Software that filters traffic entering and leaving one host, such as a PC. |
| NGFW | Next-Generation Firewall: a firewall with more advanced filtering features. |

## Questions
- What is an "end host"? → A device at the edge of the network that sends or receives data (PC, phone, server). Switches and routers are not end hosts; they only pass data along.


