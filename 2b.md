Q. Setting up small computer networks and Hands on networking commands:

B. Switch and Router Configuration using Cisco Packet Tracer and Switch Port Assignment

**Step-1: **Setup

| **Source Device** | **Source Port** | **Destination Device** | **Destination Port** |
|---|---|---|---|
| PC0 | Fa0 | Switch0 | Fa0/1 |
| PC1 | Fa0 | Switch0 | Fa0/2 |
| PC2 | Fa0 | Switch1 | Fa0/1 |
| PC3 | Fa0 | Switch1 | Fa0/2 |
| Switch0 | Gig0/1 | Router0 | Gig0/0 |
| Switch1 | Gig0/1 | Router0 | Gig0/1 |

**Step-2: **IP Config

| **Device** | **IP Address** | **Subnet Mask** | **Default Gateway** |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

Leave the DNS Server unchanged.

**Step-3: **Router Config

![Screenshot_2026-12-03_121119.png](assets/Screenshot_2026-12-03_121119.png)

**Commands to remember**

| Command | Purpose |
|---|---|
| `enable` | Access advanced commands |
| `configure terminal` | Enter configuration mode |
| `hostname R1` | Rename the router |
| `interface gigabitEthernet 0/0` | Select the router port |
| `ip address` | Assign an IP address to the port |
| `no shutdown` | Enable the port |
| `exit` | Return to the previous mode |
| `end` | Exit configuration mode |

**Step-4: **Switch0 Config

CLI

enable

configure terminal

hostname S1

interface fastEthernet 0/1

description PC0

switchport mode access

no shutdown

exit

interface fastEthernet 0/2

description PC1

switchport mode access

no shutdown

exit

interface gigabitEthernet 0/1

description Router-R1

switchport mode access

no shutdown

exit

end

show interfaces status

**Step-5: **Switch1 Config

enable

configure terminal

hostname S2

interface fastEthernet 0/1

description PC2

switchport mode access

no shutdown

exit

interface fastEthernet 0/2

description PC3

switchport mode access

no shutdown

exit

interface gigabitEthernet 0/1

description Router-R1

switchport mode access

no shutdown

exit

end

show interfaces status

**Step-6: **Test Connectivity

PC0 -> Desktop -> Command Prompt

Same LAN: ping 192.168.1.11

Router: ping 192.168.1.1

Different LAN:

ping 192.168.2.10

ping 192.168.2.11

**Step-7: **Check MAC Address Table

Switch0

![Screenshot_2026-12-03_124714.png](assets/Screenshot_2026-12-03_124714.png)

Switch1

![Screenshot_2026-12-03_125025.png](assets/Screenshot_2026-12-03_125025.png)
