Q. Implement Subnetting and Test IP Addressing Schemes using a packet tracer tool. 

**Step-1: Network Topology**

![Screenshot_2026-12-07_125504.png](assets/Screenshot_2026-12-07_125504.png)

R0 -> gigabit0/0 -> gigabit0/1 -> Switch0

R0 -> gigabit0/1 -> gigabit0/1 -> Switch1

Switch0 -> fastEthernet0/1 -> fastEthernet0 -> PC0

Switch0 -> fastEthernet0/2 -> fastEthernet0 -> PC1

Switch1 -> fastEthernet0/1 -> fastEthernet0 -> PC2

Switch1 -> fastEthernet0/2 -> fastEthernet0 -> PC3

**Step-2: Subnetting**

Org network: 192.168.1.0/24

We will borrow 1 bit from the host portion to create two subnets.

- Number of subnets = 21=2

- Usable hosts per subnet = 2^7-2=126

- New prefix = /25

- New subnet mask = 255.255.255.128

| **Parameter** | **Subnet 1** | **Subnet 2** |
|---|---|---|
| Network ID | 192.168.1.0 | 192.168.1.128 |
| First usable IP | 192.168.1.1 | 192.168.1.129 |
| Last usable IP | 192.168.1.126 | 192.168.1.254 |
| Broadcast IP | 192.168.1.127 | 192.168.1.255 |
| Subnet mask | 255.255.255.128 | 255.255.255.128 |

**Step-3: IP Address Config**

**PC**

| **Device** | **IP address** | **Default gateway** |
|---|---|---|
| PC0 | 192.168.1.2 | 192.168.1.1 |
| PC1 | 192.168.1.3 | 192.168.1.1 |
| PC2 | 192.168.1.130 | 192.168.1.129 |
| PC3 | 192.168.1.131 | 192.168.1.129 |

Set subnet mask to 255.255.255.128 for all 4 PCs

**Router**

enable

configure terminal

interface gigabitEthernet 0/0

ip address 192.168.1.1 255.255.255.128

no shutdown

exit

interface gigabitEthernet 0/1

ip address 192.168.1.129 255.255.255.128

no shutdown

exit

end

write memory

**Verify**

show ip interface brief

show ip route

**Step-4: Test Connectivity**

**PC1 -> Desktop -> CLI**

ping 192.168.1.3

Ping 192.168.1.130

Ping 192.168.1.131
