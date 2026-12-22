# Day 5 – Ethernet LAN Switching (Part 1)

```
Whole: how a switch moves one Ethernet frame inside a LAN
  ↓
1. Names for data at each layer (PDU)
   └─ 1.1 L4 segment → L3 packet → L2 frame
  ↓
2. What's inside an Ethernet frame
   ├─ 2.1 Preamble + SFD (sync, "frame starts now")
   ├─ 2.2 Header: Dest MAC · Source MAC · Type/Length
   ├─ 2.3 Payload (the packet)
   └─ 2.4 Trailer: FCS (error check)
  ↓
3. What a MAC address looks like
   └─ 3.1 48 bits = 12 hex digits; first half = OUI (vendor)
  ↓
4. What a switch does with a frame
   ├─ 4.1 Learn: source MAC + incoming port → MAC table
   ├─ 4.2 Forward: dest MAC known → out that one port
   └─ 4.3 Flood: dest MAC unknown → out every port except the incoming one
```

## Details
- LAN = a network in a small area (home, office).
- Preamble 7 bytes (10101010… to sync clocks), SFD 1 byte (10101011).
- Dest MAC 6 + Source MAC 6 + Type/Length 2 + FCS 4 → header + trailer = 18 bytes.
- Type/Length: 1536 or more = Type (0x0800 = IPv4, 0x86DD = IPv6); 1500 or less = payload length.
- FCS = a CRC value. The receiver recalculates it; a mismatch means the frame was damaged.
- MAC example: 0c2f.b011.9d00 → OUI 0c2f.b0 + device part 11.9d00. Burned in by the vendor, unique.
- Known unicast → forwarded; unknown unicast → flooded.
- The switch learns only from the SOURCE MAC, never the destination.
- My lab (12/21): cleared the table, pinged between 3 PCs → `show mac address-table` showed 3 DYNAMIC rows on 3 ports; in Simulation mode the first frame was flooded.