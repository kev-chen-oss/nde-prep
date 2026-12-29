# Day 6 – ARP

PC0 pings PC1 for the first time
  ↓
1. PC0 knows the IP, but not the MAC address of this IP
  ↓
2. ARP request: sent to all devices in the LAN
   └─ broadcast, DEST MAC = FFFF.FFFF.FFFF
  ↓
3. ARP reply: sent to PC0 only
   └─ unicast, from PC1
  ↓
4. PC0 saves it in its ARP table (IP → MAC)
  ↓
5. PC0 puts PC1's MAC in the frame and sends the ping
  ↓
6. SW1 looks in its MAC address table to find the port (MAC → port)