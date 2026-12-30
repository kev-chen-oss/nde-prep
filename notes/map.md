# Map – one packet's trip

```
Whole: my Mac opens a website
  ↓
1. DNS turns the name into an IP address                    (later: Day 38)
  ↓
2. TCP three-way handshake opens the connection             (later: Day 30)
  ↓
3. Is the target in my own network?
   └─ no → send it to the default gateway                   (next: Day 7–8, 11)
  ↓
4. Cross the LAN with MAC addresses
   ├─ 4.1 ARP: request = broadcast, reply = unicast
   │      → saved in the ARP table (IP → MAC)               (done: Day 6)
   ├─ 4.2 Switch learns: source MAC + incoming port
   │      → saved in the MAC table (MAC → port)             (done: Day 5)
   └─ 4.3 Switch sends: known MAC → one port,
          unknown MAC → flood                               (done: Day 5)
  ↓
5. The bits leave as electrical or light signals            (done: Day 2)
  ↓
6. Routers forward it hop by hop → server → reply comes back (later: Day 11–12)
```
