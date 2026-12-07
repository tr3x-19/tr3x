Q. Dynamic Routing Deployment via RIP.

**Step-1: Add Devices**

![Screenshot_2026-12-05_140404.png](assets/Screenshot_2026-12-05_140404.png)

**Step-2: IP Address scheme**

**Router IP Address**

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 10.0.12.1 | 255.255.255.252 |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 |
| R2 | G0/0 | 10.0.12.2 | 255.255.255.252 |
| R2 | G0/1 | 10.0.23.1 | 255.255.255.252 |
| R2 | G0/2 | 192.168.2.1 | 255.255.255.0 |
| R3 | G0/0 | 10.0.23.2 | 255.255.255.252 |
| R3 | G0/1 | 192.168.3.1 | 255.255.255.0 |

**PC IP Address**

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

**Step-3: Router Interface Config**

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

**Verify interface configuration**

show ip interface brief

**Step-4: Test Connectivity before RIP**

PC1

ping 192.168.1.1

Success

ping 192.168.3.10

Fail

**Step-5: RIPv2 Config**

**RIP Config from R1**

enable

configure terminal

router rip

version 2

no auto-summary

network 10.0.0.0

network 192.168.1.0

exit

end

**RIP Config from R2**

enable

configure terminal

router rip

version 2

no auto-summary

network 10.0.0.0

network 192.168.2.0

exit

end

**RIP Config from R3**

enable

configure terminal

router rip

version 2

no auto-summary

network 10.0.0.0

network 192.168.3.0

exit

end

**Step-6: Verify RIP Config**

**On all 3 routers**

show ip protocols

**Step-7: Verify routing table**

show ip route

**Step-8: Test end to end connections**

**PC1**

ping 192.168.2.10

ping 192.168.3.10

**PC2**

ping 192.168.1.10

ping 192.168.3.10

**PC3**

ping 192.168.1.10

ping 192.168.2.10
