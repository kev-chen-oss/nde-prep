# Day 3 · OSI Model and TCP/IP Suite
Date: 2026-12-10


## Recall sheet (memorize this)

### 30-second answer (say it out loud, no notes)
Protocols are rules for exchanging data, and standards let devices from different vendors work together.
The TCP/IP model splits networking into five layers: Physical, Local Network, Internet, Transport and Application.
The Physical layer sends bits as electrical, light or radio signals.
The Local Network layer delivers frames hop by hop inside a LAN, using MAC addresses; switches work here.
The Internet layer delivers packets end to end between hosts, using IP addresses; routers work here.
The Transport layer uses port numbers to hand data to the right process, and the Application layer has protocols like HTTP.
When a host sends data, each layer adds a header, and Layer 2 also adds a trailer, so data becomes a segment, then a packet, then a frame.
The older OSI model has seven layers; its Session, Presentation and Application layers fit into the TCP/IP Application layer.

### Quick recall (cover the right column)
| Question | Answer |
|---|---|
| The 5 TCP/IP layers, bottom to top? | Physical, Local Network, Internet, Transport, Application |
| The 7 OSI layers, bottom to top? | Physical, Data Link, Network, Transport, Session, Presentation, Application |
| Which OSI layers become the TCP/IP Application layer? | Session, Presentation, Application (L5-L7) |
| Protocol vs standard? | Rules for exchanging data vs an agreed spec so different vendors' devices work together |
| Who standardizes Ethernet / IP and TCP / OSI? | IEEE (802.3) / IETF, in RFCs / ISO |
| Who designed TCP, and when? | Vint Cerf and Bob Kahn, 1974 |
| PDU at L4, L3, L2, L1? | Segment (TCP) or datagram (UDP), packet, frame, bits |
| What does encapsulation add, and which layer adds a trailer? | A header at each layer going down; only L2 also adds a trailer |
| Hop-to-hop or end-to-end: L2? L3? | L2 = hop-to-hop with MAC; L3 = end-to-end with IP |
| What does a port number identify? | The process (application) on a host |
| Switch vs router: which layer? | Switch = L2 (MAC), router = L3 (IP) |
| What is a payload? | The data a PDU carries, i.e. the PDU of the layer above |
| Adjacent-layer vs same-layer interaction? | Layers on one device serving the layer above vs the same layer on two devices talking through its header |

### Memory hooks
- Sending a letter: port = which person in the house, IP = the house address (same for the whole trip), MAC = the next post office (changes at every stop).
- OSI bottom to top: "Please Do Not Throw Sausage Pizza Away" (Physical, Data Link, Network, Transport, Session, Presentation, Application).
- Going down, the data gets wrapped: segment → packet → frame. Only the frame is wrapped at both ends (header + trailer).

### Draw from memory
```
Going down (encapsulation)                          PDU
L5 Application                     [Data]           data
L4 Transport                  [L4H][Data]           segment / datagram
L3 Internet              [L3H][L4H][Data]           packet
L2 Local Network    [L2H][L3H][L4H][Data][L2T]      frame
L1 Physical         01011010010110100101101001      bits

OSI (7)                     TCP/IP (5)
7 Application  ┐
6 Presentation ├──────────► Application
5 Session      ┘
4 Transport    ───────────► Transport
3 Network      ───────────► Internet
2 Data Link    ───────────► Local Network
1 Physical     ───────────► Physical
```
(De-encapsulation is the same picture read from the bottom up: each layer removes its own header.)

Done when: I can say the 30-second answer, draw the encapsulation stack and the OSI-to-TCP/IP map, and answer every quick-recall question without looking.



## Key ideas (in my own words)
- A networking model splits networking into layers, and each layer has its own job.
- The TCP/IP model has 5 layers (Physical, Local Network, Internet, Transport, Application); the OSI model has 7.
- L2 uses MAC addresses for hop-to-hop delivery, L3 uses IP addresses for end-to-end delivery, and L4 uses port numbers to find the right process on the host.
- When data goes down the stack, each layer adds a header (L2 also adds a trailer); the receiver removes them on the way up.
- Same-layer interaction is between the same layer on two devices; adjacent-layer interaction is between layers on the same device.

## Terms
| Term | One-line meaning |
|---|---|
| Protocol | A set of rules for how devices exchange data |
| Standard | An agreed specification so devices from different vendors can work together |
| Networking model | A framework that splits networking functions and protocols into layers |
| OSI model | ISO's 7-layer reference model (Physical, Data Link, Network, Transport, Session, Presentation, Application) |
| TCP/IP suite | The protocols and the 5-layer model the Internet actually uses, named after TCP and IP |
| Application layer | Protocols for communication between application processes; defines how applications format, send and interpret data (e.g. HTTP) |
| Transport layer | Provides communication between processes on the end hosts, using port numbers to deliver data to the right process (e.g. the web server or the file server on that host) |
| Internet layer (aka Network, L3) | Provides end-to-end delivery between hosts across networks using IP addresses; routers forward packets hop by hop toward the destination IP |
| Local Network layer (aka Data Link, L2) | Provides hop-to-hop delivery within a local network using MAC addresses (which identify the interfaces) and switches |
| Physical layer | Sends bits as electrical, optical, or radio signals over the physical medium (it defines cables, connectors, signal levels, and link speeds) |
| hop | A hop is one step along the path between two devices |
| MAC (Media Access Control) address | The Layer 2 address that identifies a network interface |
| Encapsulation | Going down the layers, each layer adds its own header (L2 also adds a trailer) |
| De-encapsulation | Going up the layers on the receiver, each layer removes its header (and the L2 trailer) |
| Header / Trailer | Control information added before / after the payload; only L2 adds a trailer |
| Payload | The data a PDU carries, i.e. the whole PDU of the layer above (e.g. a packet's payload is a segment) |
| PDU | Protocol Data Unit: the unit of data at a given layer |
| Segment / Datagram (L4 PDU) / Packet (L3 PDU) / Frame (L2 PDU) | Segment (TCP) or datagram (UDP): data + an L4 header. Packet: a segment + an L3 header. Frame: a packet + an L2 header and trailer |
| Port number | Identifies the process on each host |
| Adjacent-layer interaction | On the same device, each layer provides a service to the layer above it and is serviced by the layer below it |
| Same-layer interaction | Each layer communicates with the same layer on other devices, by reading the header that layer added |

## OSI vs TCP/IP
| OSI layer | TCP/IP layer | PDU | Example protocols / devices |
|---|---|---|---|
| L7 Application | Application | data | HTTP, HTTPS, DNS |
| L6 Presentation | Application | data | data format, encryption |
| L5 Session | Application | data | open / manage / close sessions |
| L4 Transport | Transport | segment (TCP) / datagram (UDP) | TCP, UDP; port numbers |
| L3 Network | Internet | packet | IP; routers |
| L2 Data Link | Local Network | frame | Ethernet, MAC addresses; switches |
| L1 Physical | Physical | bits | cables, connectors, fiber, radio |

The important thing in this class is that you know the layers, their general roles and the idea of PDUs and layer interaction.

## Questions
-