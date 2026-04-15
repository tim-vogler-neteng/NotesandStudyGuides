---
title: IS-IS Concepts for JNCIS-SP
date: 2026-04-15
tags: [juniper, is-is, networking]
---

## IS-IS

### Terms

- **ES** - End system - Originate packets. ES-ES == Host to host
- **IS** - Intermediate system - Pass packets. IS-IS == traffic between routers

### Link-State Database

- Runs the Dijkstra SPF algorithm

### IS-IS Protocol Data Units (PDUs)

- **IIH** - Hello PDUs are used to discover neighbors and maintain adjacencies. They contain information about the router's identity, its capabilities, and its configured area
  - **L1 LAN IIH**: Used by Level 1 routers on multi-access networks (like Ethernet).
  - **L2 LAN IIH**: Used by Level 2 routers on multi-access networks.
  - **P2P IIH**: A single format used for point-to-point links, regardless of the level.
- **LSP** (Link State PDUs) - carry the actual routing information, including connected neighbors, configured prefixes, and metric costs.
  - **L1 LSP**: Contains routing information for the local area.
  - **L2 LSP**: Contains backbone routing information. Each LSP has a sequence number, a checksum, and a remaining lifetime to ensure the network stays updated with the freshest data.
- **CSNP** (Complete Sequence Number PDUs) - contain a complete list of all LSPs currently held in a router's Link State Database (LSDB). They are used to ensure every router in the area has a consistent view of the network.
  - **L1 CSNP**: Summarizes the Level 1 LSDB.
  - **L2 CSNP**: Summarizes the Level 2 LSDB. On LAN segments, the Designated Intermediate System (DIS) sends these periodically. On Point-to-Point links, they are typically sent only when the link first comes up.
- **PSNP** (Partial Sequence Number PDUs) - used to request missing information or to acknowledge the receipt of specific LSPs. Unlike CSNPs, they only list a subset of LSPs.
  - **L1 PSNP / L2 PSNP**: Used to "fill the gaps" if a router realizes it is missing an LSP after hearing a CSNP, or as an explicit ACK on point-to-point links.

### Type, Length, Values (TLVs)

| TLV Type | Name                       | Primary Usage                  |
|----------|----------------------------|--------------------------------|
| 1        | Area Addresses             | Adjacency formation            |
| 22       | Extended IS Reachability   | Wide metrics for neighbors     |
| 129      | Protocols Supported        | IPv4 / IPv6 capability         |
| 135      | Extended IP Reachability   | Wide metrics for IPv4 prefixes |
| 236      | IPv6 Reachability          | IPv6 prefix advertisements     |
| 242      | Router CAPABILITY          | Advertising SR/TE features     |

### Adjacencies and Neighbors

### Levels and Areas

- A single AS can be divided into smaller groups (areas)
- Level 1 ISs route within an area or toward a level 2 router
- Level 2 ISs route between areas and toward other ASs

### Designated Intermediate System (DIS)

### Metrics

- In IS-IS, metrics are the "cost" assigned to an interface to influence path selection.
- Unlike OSPF, which can automatically calculate cost based on bandwidth, IS-IS metrics are traditionally static and require manual configuration.
- **Narrow Metrics** - the default and only supports 0–63
  - The field is only 6 bits
- **Wide Metrics**
  - Metrics field is expanded to 24 bits
  - Required for both Traffic Engineering (TE) and Segment Routing

```
set protocols isis level 1 wide-metrics-only
set protocols isis level 2 wide-metrics-only
```

### Configuration, Monitoring, and Troubleshooting

- Levels, interfaces and adjacencies
- Additional basic options
- Routing policy application
- Troubleshooting tools

```
root@R2-P> show isis adjacency
Interface             System         L State         Hold (secs) SNPA
ge-0/0/1.0            R4-P          ! 2 Up                     8  50:0:0:4:0:3
ge-0/0/2.0            R1-PE         ! 1 Up                    23  50:0:0:1:0:2
```

**Breakdown of the headers:**

- **Interface**: The specific local physical or logical interface (like `ge-0/0/1.0`) where the neighbor was discovered.
- **System**: The System ID or Hostname of the neighbor router. If the router can resolve the ID, you'll see a name (like `R1-PE`); otherwise, you see the raw hex ID.
- **L**: Short for Level. IS-IS uses Level 1 (intra-area) and Level 2 (inter-area). This tells you which type of relationship you have.
- **State**: The status of the adjacency. `Up` is what you want; `Down`, `Initialize`, or `Reject` indicate configuration or connectivity issues.
- **Hold**: The Dead Timer. It counts down until the next Hello packet is expected. If it hits 0, the neighbor is considered dead and the adjacency drops.
- **SNPA**: Subnetwork Point of Attachment. On Ethernet, this is simply the MAC address of the neighbor's interface.
- **Exclamation Point (!)**: Indicates that the neighbor is the Designated Intermediate System (DIS) (similar to a DR in OSPF).

### IS-IS PDU Types & Functions

| PDU Type | Name                         | Sent By       | Network Type | Purpose / Special Info                                                                                             |
|----------|------------------------------|---------------|--------------|---------------------------------------------------------------------------------------------------------------------|
| IIH      | IS-IS Hello                  | All Routers   | LAN or P2P   | Establishes and maintains adjacencies. P2P hellos are common for both levels; LAN hellos are specific to L1 or L2.  |
| LSP      | Link State PDU               | All Routers   | All          | The "LSA" of IS-IS. Carries all routing info (prefixes, neighbors, metrics) in TLVs. Flooded throughout the level.  |
| CSNP     | Complete Sequence Number PDU | DIS (on LAN)  | LAN or P2P   | The "Table of Contents" for the LSDB. On LANs, the DIS sends these periodically (default 10s) to keep everyone synced. |
| PSNP     | Partial Sequence Number PDU  | Any Router    | LAN or P2P   | Used to request a missing LSP or acknowledge receipt of an LSP (on P2P links only).                                 |
