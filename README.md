# Two VLANs. One Router

Two PCs on the same switch are in different VLANs. How can they communicate? In this CCNA lab, you’ll configure **router-on-a-stick** using one router interface, one 802.1Q trunk, and a separate default gateway for each VLAN.

## Lab setup

Use one Cisco IOS router, one managed switch, and two PCs in Packet Tracer. Connect the PCs to switch ports `Fa0/1` and `Fa0/2`. Connect switch port `Gi0/1` to router port `Gi0/0`. Adjust the interface names if your devices use different ports.

| Device | VLAN | IP address | Default gateway |
|---|---:|---|---|
| PC 1 | 10 | `192.168.10.10/24` | `192.168.10.1` |
| PC 2 | 20 | `192.168.20.10/24` | `192.168.20.1` |

## Configure the switch

Create both VLANs, assign the PC ports, and allow VLANs 10 and 20 on the trunk to the router.

```text
configure terminal
vlan 10
exit
vlan 20
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
```

## Configure the router

Create one subinterface per VLAN. Each subinterface handles its VLAN’s tagged frames and provides that VLAN’s default gateway.

```text
configure terminal
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
```

## Verify connectivity

1. From PC 1, ping `192.168.10.1`.
2. From PC 2, ping `192.168.20.1`.
3. From PC 1, ping `192.168.20.10` to test inter-VLAN routing.

If a gateway ping fails, use `show vlan brief` to check the switch access ports, `show interfaces trunk` to confirm both VLANs are allowed, and `show ip interface brief` on the router to check the subinterfaces. If both gateway pings succeed but the cross-VLAN ping fails, recheck the PCs’ subnet masks and default gateways.

## Keep learning

[Explore AimNxt’s CCNA and CCNP Networking Course in Hyderabad](https://aimnxt.org/ccna-ccnp-networking-course-in-hyderabad.html)
