# Day 2 · Interfaces and Cables
Date: 2026-11-30

## Key ideas (in my own words)
- Ethernet standards are defined by IEEE 802.3. In a name like 10BASE-T, "10" is the speed in Mbps, "BASE" means baseband signaling, and "T" means twisted pair. A UTP cable can be up to 100 meters long.
- At 10 and 100 Mbps, a UTP cable uses only 2 pairs: pins 1, 2 and pins 3, 6. At 1000 Mbps, it uses all 4 pairs, and each pair can send and receive.
- Routers, firewalls and PCs are in one group. Switches are in the other group. Different groups use a straight-through cable. The same group uses a crossover cable.
- Auto MDI-X lets a device detect which pins its neighbor sends on and change its own pins to match. With Auto MDI-X, either cable type works.
- Single-mode fiber reaches the longest distance, but its SFPs are expensive. Multimode fiber is cheaper, but it reaches a shorter distance. UTP is the cheapest, but it only reaches 100 meters and is affected by EMI.

## Terms
| Term | One-line meaning |
|---|---|
| Ethernet / IEEE 802.3 | A collection of network protocols and standards for wired LANs |
| 10BASE-T | Ethernet over twisted-pair copper cable, 10 Mbps |
| 100BASE-T (Fast Ethernet) | Ethernet over twisted-pair copper cable, 100 Mbps |
| 1000BASE-T (Gigabit Ethernet) | Ethernet over twisted-pair copper cable, 1 Gbps |
| 10GBASE-T | Ethernet over twisted-pair copper cable, 10 Gbps |
| UTP | Unshielded Twisted Pair: copper cable with 4 twisted pairs (8 wires); the twisting reduces EMI |
| RJ45 | The 8-pin connector at the end of a UTP cable |
| Straight-through cable | Pin 1 connects to pin 1, pin 2 to pin 2, and so on. Used between different groups: PC to switch, router to switch |
| Crossover cable | Pins 1, 2 on one end connect to pins 3, 6 on the other end. Used within the same group: switch to switch, router to router, PC to PC, router to PC |
| MDI / MDI-X | MDI: PCs, routers and firewalls send on pins 1, 2 and receive on pins 3, 6. MDI-X: switches send on pins 3, 6 and receive on pins 1, 2 |
| Auto MDI-X | A device detects which pins its neighbor sends on and adjusts its own pins, so the two devices can talk with either cable type |
| SFP transceiver | Small Form-Factor Pluggable: a module you plug into a switch or router port so the port can use a fiber cable |
| Single-mode fiber | Narrow core. Light enters at a single angle from a laser-based transmitter. Longest distance, more expensive SFPs |
| Multimode fiber | Wider core. Light enters the core at multiple angles (modes). Shorter distance than single-mode, cheaper |
| Full-duplex | Both devices can send and receive at the same time |
| Half-duplex | Only one device can send at a time (old hubs worked this way) |

## UTP vs fiber
| | UTP | Fiber |
|---|---|---|
| Cost | Lower | Higher (SFPs, especially single-mode) |
| Max distance | 100 m | Hundreds of meters (multimode) to many km (single-mode) |
| EMI | Can be affected | Not affected |
| Security | Leaks a faint signal that can be copied | Does not leak a signal |

## Questions
-