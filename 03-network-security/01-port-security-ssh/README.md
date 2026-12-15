# Port Security and Secure Remote Management (SSH) — Cisco Packet Tracer

## Overview
This lab demonstrates two fundamental Layer 2 and management security features on a Cisco switch: **switchport port security**, which restricts which devices may connect to each access port, and **SSH**, which replaces insecure Telnet for remote administration. A rogue PC is used to trigger and observe a port-security violation.

## Objectives
- Assign IPv4 addresses and a management interface (SVI) on the switch.
- Configure access ports and shut down unused ports.
- Enable port security with sticky MAC learning and a violation action.
- Configure secure remote access with SSH (local user, RSA key, VTY lines).
- Verify port security and test a violation with a rogue device.
- Verify remote management over SSH.

## Network Topology
- 1 Cisco 2960 switch: SW1
- 3 PCs: PC0, PC1 and PC2 (authorized)
- 1 PC: PC-ROGUE (unauthorized, used for the violation test)
- 1 Admin PC for remote management

## IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| SW1 | VLAN 1 (management) | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | FastEthernet0 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |
| Admin PC | FastEthernet0 | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 |

## Switch Management IP Configuration

```text
hostname SW1
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

## Port Security Configuration

Port security is enabled on the access ports used by the authorized PCs. Each port learns one MAC address dynamically (sticky) and shuts down on a violation.

```text
interface range FastEthernet0/1 - 3
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

Unused ports are disabled to reduce the attack surface:

```text
interface range FastEthernet0/4 - 24
 shutdown
```

## SSH Configuration

Telnet is replaced by SSH for remote management. An RSA key, a local user and encrypted passwords are configured.

```text
hostname SW1
ip domain-name lab.local
username admin privilege 15 secret Str0ngP@ss
enable secret Enabl3P@ss
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
line console 0
 password C0nsoleP@ss
 login
```

## Verification

- `show port-security` — lists the secured ports, max addresses and violation counters.
- `show port-security interface FastEthernet0/1` — shows the secured port state and the learned sticky MAC address.
- `show running-config` — confirms the sticky MAC addresses saved on the access ports.
- `show ip ssh` — confirms SSH version 2 is enabled.

Expected results:

- The authorized PCs (PC0–PC2) communicate normally on the secured ports.
- When PC-ROGUE is connected to a secured port, the port-security violation triggers and the port moves to the **err-disabled** state (traffic blocked).
- Remote login with Telnet is refused; login over SSH with the `admin` account is successful.

## Project File
- `05-port-security-ssh.pkt` — Cisco Packet Tracer topology.

## Tools
Cisco Packet Tracer, Cisco IOS CLI, Layer 2 security (port security), SSH, AAA local authentication.
