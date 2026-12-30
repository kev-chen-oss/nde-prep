# M1 – Office Switching

Three PCs talk to each other through one switch in the same LAN.

## Topology

![Topology](topology.png)

The switch is a Cisco 2960. Its hostname is SW1.

| PC | IP address | MAC address | SW1 port |
|---|---|---|---|
| PC0 | 192.168.1.1 | 0001.6490.79ba | Fa0/1 |
| PC1 | 192.168.1.2 | 000c.8532.2358 | Fa0/2 |
| PC2 | 192.168.1.3 | 0007.ec02.7d9d | Fa0/3 |

All PCs use the subnet mask 255.255.255.0. They are in the same network, so they don't need a default gateway.

## What I built

- I connected three PCs to one switch.
- I gave each PC an IP address in the same network.
- I set the hostname to SW1 and protected privileged mode with `enable secret`.
- I saved the config with `write memory`.

## Why it works

1. PC0 wants to ping PC1. It knows the IP address, but not the MAC address.
2. PC0 sends an ARP request. It is a broadcast, so every PC in the LAN gets it.
3. Only PC1 replies. PC0 saves PC1's MAC address in its ARP table.
4. PC0 puts that MAC address in the frame and sends the ping.
5. SW1 looks up the MAC address in its table and sends the frame out of one port.

ARP links an IP address to a MAC address. The MAC table links that MAC address to a port.

## How I verified it

**1. The PC's ARP table.** I pinged the other two PCs from PC0, then ran `arp -a`. It shows both PCs as dynamic entries.

![ARP table on PC0](verify-arp.png)

**2. The switch's MAC address table.** I ran `show mac address-table` on SW1. It shows three dynamic entries on three ports.

![MAC address table on SW1](verify-mac-table.png)

The MAC addresses in the two tables match.

## Problem and fix

- **Symptom:** SW1 showed only two MAC addresses, and `arp -a` showed only one PC.
- **Cause:** PC2 had not sent any traffic recently. A switch learns a MAC address only when that device sends a frame.
- **Fix:** I pinged PC2.
- **Check:** SW1 then showed three entries, and `arp -a` showed both PCs.
