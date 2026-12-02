# enterprise-network-segmentation-lab
Hands on enterprise networking lab demonstrating VLAN segmentation, 802.1Q trunking, Cisco IOS configuration, and network troubleshooting using Cisco Packet Tracer.
Enterprise Network Segmentation & Routing Lab

Project Overview

Designed and configured a simulated enterprise network using Cisco Packet Tracer to develop hands-on experience with network segmentation, switch configuration, trunking, and network troubleshooting.

This project simulates an enterprise environment where multiple departments operate on separate VLANs across interconnected Cisco switches.

Network Topology



Technologies Used

Cisco Packet Tracer

Cisco IOS

Layer 2 Switching

Virtual Local Area Networks (VLANs)

IEEE 802.1Q Trunking

TCP/IP

Command-Line Interface (CLI)

Network Infrastructure

Device

Function

HOUSwitch1

Access Switch

HOUSwitch2

Access Switch

End Devices

Department Workstations

VLAN Configuration

VLAN ID

Department

10

IT

20

Engineering

Implemented Configurations

Configured Cisco switch hostnames.

Created VLANs for departmental network segmentation.

Configured 802.1Q trunking between switches.

Restricted trunk traffic to designated VLANs.

Verified VLAN availability and spanning-tree forwarding status.

Verification Commands

show vlan brief

show interfaces trunk

show running-config

ping (end-to-end testing)

Verified Results

GigabitEthernet0/2 successfully operating in trunk mode on both switches.

IEEE 802.1Q encapsulation verified.

VLANs 10 and 20 allowed and active across the trunk.

VLANs 10 and 20 in spanning-tree forwarding state.

Native VLAN configured as VLAN 1.

Future Enhancements

Complete end-to-end connectivity testing.

Implement inter-VLAN routing.

Configure DHCP services.

Implement access control lists.

Expand the network to multiple geographical locations.

Configure dynamic routing using OSPF.

Project Files

Enterprise-Network-Segmentation.pkt

Network-Topology.png

Skills Demonstrated

Network configuration, VLAN segmentation, trunking, Cisco IOS CLI, Layer 2 troubleshooting, and technical documentation.
