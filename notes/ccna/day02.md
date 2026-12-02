# Day 2 · Interfaces and Cables
Date: 2026-11-30

## Recall sheet (memorize this)

### 30-second answer (say it out loud, no notes)
Ethernet is defined by IEEE 802.3.
In a name like 1000BASE-T, the number is the speed in Mbps, BASE means baseband, and T means twisted pair.
A UTP cable can be up to 100 meters long.
At 10 and 100 Mbps, only two pairs are used: pins 1 and 2, and pins 3 and 6. Gigabit uses all four pairs, in both directions.
PCs, routers and firewalls send on pins 1 and 2; switches send on pins 3 and 6.
So between different groups we use a straight-through cable, and within the same group we use a crossover cable, unless Auto MDI-X adjusts the pins automatically.
For longer distances we use fiber with SFP modules. Multimode is cheaper but shorter; single-mode goes the farthest, but its SFPs cost more.
Fiber is also not affected by EMI and does not leak a signal.

### Quick recall (cover the right column)
| Question | Answer |
|---|---|
| What does 1000BASE-T mean? | 1000 Mbps, baseband, twisted pair |
| Max length of a UTP cable? | 100 meters |
| Which pins are used at 10/100 Mbps? | 1, 2 and 3, 6 |
| How many pairs at 1 Gbps? | All 4, and each pair sends and receives |
| Who sends on pins 1, 2 (MDI)? | PCs, routers, firewalls |
| Who sends on pins 3, 6 (MDI-X)? | Switches |
| PC to switch: which cable? | Straight-through |
| Switch to switch, router to router, PC to router? | Crossover |
| What does Auto MDI-X do? | Detects which pins the neighbor sends on and adjusts, so either cable works |
| What is an SFP? | A pluggable module that lets a switch or router port use fiber |
| Single-mode vs multimode? | Narrow core, laser, longest distance, pricier SFPs vs wider core, many angles, shorter, cheaper |
| Why choose fiber over UTP? | Longer distance, no EMI, does not leak a signal |
| Full-duplex vs half-duplex? | Both sides send at the same time vs only one at a time (old hubs) |

### Memory hooks
- Same group → Swap (crossover). Different group → Direct (straight-through).
- PC, router, firewall are one team; the switch is the odd one out.
- Single-mode = one laser beam, straight down a thin core, goes far. Multimode = light bouncing at many angles, fades sooner.

### Draw from memory
```
Straight-through (different groups)
PC     TX 1,2 ─────────► 1,2 RX   Switch
       RX 3,6 ◄───────── 3,6 TX

Crossover (same group)
PC-A   TX 1,2 ─────────► 3,6 RX   PC-B
       RX 3,6 ◄───────── 1,2 TX
```

Done when: I can say the 30-second answer, draw both cable diagrams, and answer every quick-recall question without looking.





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