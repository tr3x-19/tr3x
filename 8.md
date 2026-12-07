Q. Dynamic Routing Deployment via Single-Area OSPFv2. 

**Step-1: Add devices**

![Screenshot_2026-12-05_113004.png](assets/Screenshot_2026-12-05_113004.png)

**Step-2: Connect all devices**

| **From** | **Interface** | **To** | **Interface** |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | R2 | GigabitEthernet0/0 |
| R2 | GigabitEthernet0/1 | R3 | GigabitEthernet0/0 |
| R1 | GigabitEthernet0/1 | PC1 | FastEthernet0 |
| R2 | GigabitEthernet0/2 | PC2 | FastEthernet0 |
| R3 | GigabitEthernet0/1 | PC3 | FastEthernet0 |

**Step-3: IP Address scheme**

Router IP Address

| **Router** | **Interface** | **IP Address** | **Subnet Mask** |
|---|---|---|---|
| R1 | G0/0 | 10.0.12.1 | 255.255.255.252 |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 |
| R2 | G0/0 | 10.0.12.2 | 255.255.255.252 |
| R2 | G0/1 | 10.0.23.1 | 255.255.255.252 |
| R2 | G0/2 | 192.168.2.1 | 255.255.255.0 |
| R3 | G0/0 | 10.0.23.2 | 255.255.255.252 |
| R3 | G0/1 | 192.168.3.1 | 255.255.255.0 |

PC IP Address

| **Device** | **IP Address** | **Subnet Mask** | **Default Gateway** |
|---|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

**Step-4: Configure Router interfaces**

**R1 Configuration**

enable

configure terminal

hostname R1

interface gigabitEthernet 0/0

ip address 10.0.12.1 255.255.255.252

no shutdown

exit

interface gigabitEthernet 0/1

ip address 192.168.1.1 255.255.255.0

no shutdown

exit

end

**R2 Configuration**

enable

configure terminal

hostname R2

interface gigabitEthernet 0/0

ip address 10.0.12.2 255.255.255.252

no shutdown

exit

interface gigabitEthernet 0/1

ip address 10.0.23.1 255.255.255.252

no shutdown

exit

interface gigabitEthernet 0/2

ip address 192.168.2.1 255.255.255.0

no shutdown

exit

end

**R3 Configuration**

enable

configure terminal

hostname R3

interface gigabitEthernet 0/0

ip address 10.0.23.2 255.255.255.252

no shutdown

exit

interface gigabitEthernet 0/1

ip address 192.168.3.1 255.255.255.0

no shutdown

exit

end

**Interface configuration in all routers**

show ip interface brief

**Step-5: Test Connectivity before OSPF**

ping 192.168.1.1

Success

ping 192.168.3.10

Fail

**Step-6: Configure SIngle Area OSPFv2**

Syntax

router ospf <process-id>

network <network-address> <wildcard-mask> area <area-id>

- OSPF Process ID: 1

- OSPF Area ID: 0

### **Wildcard masks**

A wildcard mask is obtained by subtracting the subnet mask from 255.255.255.255.

| **Prefix** | **Subnet Mask** | **Wildcard Mask** |
|---|---|---|
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |

**R1 OSPF Config**

enable

configure terminal

router ospf 1

network 10.0.12.0 0.0.0.3 area 0

network 192.168.1.0 0.0.0.255 area 0

exit

end

**R2 OSPF Config**

enable

configure terminal

router ospf 1

network 10.0.12.0 0.0.0.3 area 0

network 10.0.23.0 0.0.0.3 area 0

network 192.168.2.0 0.0.0.255 area 0

exit

end

**R3 OSPF Config**

enable

configure terminal

router ospf 1

network 10.0.23.0 0.0.0.3 area 0

network 192.168.3.0 0.0.0.255 area 0

exit

end

**Verify OSPF neighbors in each router**

show ip ospf neighbor

**Step-7: Routing tables**

**In each router**

Show ip route

**If we want only ospf**

Show ip route ospf

**Step-8: Test final connectivity**

**PC1**

ping 192.168.2.10

ping 192.168.3.10

**PC2**

ping 192.168.1.10

ping 192.168.3.10

**PC3**

ping 192.168.1.10

ping 192.168.2.10
