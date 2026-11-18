# ☕ Cafe Cafez — Network Design Project

**Tools:** Cisco Packet Tracer  
**Technologies:** VLANs, Router-on-a-Stick, DHCP, ACLs, 802.1Q, ARP, ICMP

## Project Overview

Back in college, I worked at a restaurant for about a year. Recently, I found myself reminiscing about those days and wondering how the restaurant's network was designed.

That curiosity inspired me to create **Cafe Cafez**, a simulated café network built using Cisco Packet Tracer.

My goal was to design a practical network for a single-floor café, similar in size to a Starbucks, while considering future expansion and security requirements.

## Network Design

![Cafe Cafez Network Topology](Network_Topology.png)

I chose a **Router-on-a-Stick (RoaS)** architecture to separate Layer 2 switching from Layer 3 routing.

To segment traffic between employees, IoT devices, and customers, I created four VLANs:

| VLAN | Purpose |
|---|---|
| 10 | Front Office |
| 20 | Back Office |
| 30 | IoT Devices |
| 40 | Guest Wi-Fi |

The router and switch communicate through an **802.1Q trunk**, allowing all four VLANs to share one physical connection.

I configured router subinterfaces as the default gateways and created DHCP pools to automatically assign IP addresses to devices through the DORA process.

## Devices and Connectivity

The simulated café includes:

- A Front Office laptop for customer-facing operations.
- A Back Office computer for sensitive business information.
- Separate access points and SSIDs for IoT and Guest Wi-Fi.
- An IP phone connected between the switch and Front Office laptop, reducing physical switch port usage.
- A simulated internet connection for future external connectivity testing.

I chose standalone wireless access points instead of a Wireless LAN Controller (WLC) to keep the design practical for a small café.

## Network Security

Security was an important part of the design.

I implemented **Access Control Lists (ACLs)** to restrict unauthorized communication between the Front Office, Back Office, and IoT networks.

I also disabled unused switch ports to reduce unnecessary network exposure.

Separate VLANs provide Layer 2 segmentation, while ACLs enforce restrictions on routed traffic.

## Testing and Troubleshooting

Using Packet Tracer's Simulation Mode, I examined traffic at different OSI layers and verified the network's behavior.

**ACL Verification:** I attempted to ping the Back Office computer from the Front Office network. After resolving the default gateway's MAC address through ARP, the laptop sent an ICMP Echo Request. The router denied the traffic based on its ACL, and Packet Tracer displayed an ICMP *Administratively Prohibited* response.

**DHCP Analysis:** I followed the DHCP Discover, Offer, Request, and Acknowledgment messages through the network. I also observed how the switch adds 802.1Q tags on trunk links and removes them when forwarding frames to access ports.

These tests strengthened my understanding of how Layer 2 forwarding, Layer 3 routing, and application-layer protocols work together.

## Lessons Learned

This project reinforced the importance of designing networks around business requirements rather than simply configuring equipment.

Some of my biggest takeaways were:

- Understanding how VLANs separate broadcast domains.
- Using ACLs to control inter-VLAN communication.
- Observing DHCP, ARP, and ICMP at the packet level.
- Balancing security, cost, and scalability in a small-business environment.

## Future Improvements

I plan to expand Cafe Cafez by exploring additional Layer 2 security controls, guest network isolation, a dedicated POS VLAN, voice VLANs, and a more realistic ISP connection.

---

**What started as a memory of my restaurant job became an opportunity to apply networking concepts to a real-world business scenario.**
