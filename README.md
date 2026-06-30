# Trunks and VLANs

A Cisco Packet Tracer project demonstrating VLAN segmentation and trunking across multiple switches, built as part of networking coursework.

## Overview

This project simulates a small network where end devices are segmented into separate VLANs across multiple switches, connected via trunk links to allow VLAN traffic to pass between switches correctly. A router is included to handle inter-VLAN routing, allowing devices in different VLANs to communicate where required.

## Topology

- Multiple switches, each hosting PCs assigned to different VLANs
- Trunk links between switches, configured to carry traffic for multiple VLANs over a single connection
- A router connected to handle routing between VLANs
- End devices (PCs) distributed across the VLANs to test connectivity and segmentation

## What This Demonstrates

- **VLAN creation and assignment** — grouping switch ports into separate VLANs to logically segment the network
- **Trunking** — configuring trunk ports between switches so VLAN traffic is correctly tagged and passed across the network rather than being isolated per switch
- **Inter-VLAN routing** — enabling communication between devices on different VLANs via the router
- **Network segmentation principles** — isolating traffic for security and organization while maintaining controlled connectivity where needed

## Tools Used

Cisco Packet Tracer

## How to View

Open `EVERYTHING_ON_TRUNKS_AND_VLAN.pkt` in [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) to view and interact with the full topology, device configurations, and test connectivity between VLANs.