# JNCIS-SP Study Guide

*Last Updated: 4/6/26*

---

## Table of Contents

1. [Protocol-Independent Routing](#protocol-independent-routing)
2. [Layer 2 Bridging and VLANs](#layer-2-bridging-and-vlans)
3. [Segment Routing](#segment-routing)
4. [Spanning-Tree Protocol](#spanning-tree-protocol)
5. [IPv6](#ipv6)
6. [Tunnels](#tunnels)
7. [High Availability](#high-availability)
8. [RIB Groups](#rib-groups)
9. [L3VPN Traffic Flow](#l3vpn-traffic-flow)
10. [OSPF](#ospf)
11. [IS-IS](#is-is)
12. [BGP](#bgp)
13. [MPLS](#mpls)
14. [Practice Questions](#practice-questions)

---

## Protocol-Independent Routing

### Static Routes

- All configuration occurs at the `[edit routing-options]` level
- Must have a valid next-hop defined

**Configurable options:**
- `qualified-next-hop` with preference value — allows independent preferences to the same destination prefix
- `no-readvertise` — prevents the route from being picked up by other routing protocols (e.g., OSPF)
- Preference value can make a static route less appealing than dynamically learned routes
- Preference values defined at `routing-options static defaults` apply to all routes unless explicitly overridden

**Example — basic IPv4 and IPv6 static routes:**
```
routing-options {
    rib inet6.0 {
        static {
            route ::/0 next-hop 2001:x:1;
        }
    }
    static {
        route 0.0.0.0/0 next-hop 192.168.86.1;
    }
}
```

---

### Aggregate Routes

- Manually defined routes representing a collection of more specific (contributing) routes
- Used to reduce the number of routes advertised
- Internal routing instabilities can be hidden from external peers
- Defined in `routing-options`; become active when at least one contributing route is active
- Default: preference `130`, next-hop `reject`
  - With `reject`: if a packet arrives for a contributing prefix that isn't in the table, the router drops it and sends ICMP unreachable

**Example:**
```
routing-options {
    aggregate {
        defaults {
            community 1:888;
        }
        route 172.29.0.0/22;
        route 172.25.0.0/16 {
            community 1:999;
            discard;
        }
    }
}
```

```
user@R1> show route 172.29.0.0/22 exact detail
```
Displays active contributing prefixes and which protocol they're learned from.

---

### Generated Routes

- Very similar to aggregate routes
- Key difference: uses the next-hop of the **primary contributing route** (the one with the lowest preference; ties broken by lowest prefix)
- Also known as a **route of last resort** — used when certain conditions are met

```
user@R1> show route hidden
```

Both generated and aggregate routes can be matched in policy using:
```
from protocol aggregate
```

---

### Martian Addresses

Host or network addresses where all routing information is ignored and never installed in the RIB.

- **IPv4:** `0.0.0.0/8`, `127.0.0.0/8`, `192.0.0.0/24`, `240.0.0.0/4`
- **IPv6:** Loopback addresses, link-local, RFC2373 space
- Additional prefixes can be added under `routing-options martians`

```
user@R1> show route martians table inet.0
```

---

### Routing Instances

- By default, Junos creates the **master** routing instance and private instances for internal hardware communication
- Additional instances can be defined by the user (policy-based routing, L2/L3 VPNs, etc.)
- Instance type, participating interfaces, and protocols are configured under `routing-instances {{ instance-name }}`

```
user@R1> ping 172.26.25.1 routing-instances new-instance
user@R1> show route instance
```

**RIB Groups** can be used to place routing information into multiple tables simultaneously.
- `instance-import` / `instance-export` — to move routes between instances

**Example RIB Group config:**
```
[edit routing-options rib-groups]
tvogler@network-hub-1# show
example-group {
    import-rib inet.0;
    import-policy test-policy;
}
```

Logical or physical interfaces can also be used to connect two routing instances.

---

### Load Balancing

- **Per-packet** — round-robin across all equal-cost egress interfaces
- **Per-flow** — maintains individual traffic flows between endpoints; provides a common path for easier QoS
  - Flows consist of common traffic traits: `[source IP, dest IP, protocol]`
- Default BGP load-balancing is **per-prefix** for IBGP peers

**L3 load balancing configuration:**
- Define in a `policy-options` policy statement using `then load-balance per-packet`
- Apply as an export policy in `routing-options`

```
[edit routing-options]
forwarding-table {
    export loadbalance-policy;
}
```

Default load balancing is **5-tuple**: source IP, dest IP, IP protocol, source port, dest port.

---

### Filter-Based Forwarding (FBF)

Allows forwarding decisions based on criteria other than destination address.

**Configuration steps:**

**1. Create a match filter (standard firewall filter with routing-instance action):**
```
[edit firewall family inet filter my-match-filter]
term match-subnet-A {
    from {
        source-address {
            172.25.0.0/24;
        }
    }
    then {
        routing-instance ISP-A;
    }
}
term match-subnet-B {
    from {
        source-address {
            172.20.20.0/24;
        }
    }
    then {
        routing-instance ISP-B;
    }
}
term accept-everything-else {
    then accept;
}
```

Apply the filter to the **ingress interface** so policy is applied as traffic routes through.

**2. Create routing instances (type `forwarding`):**
```
[edit routing-instances]
ISP-A {
    instance-type forwarding;
    routing-options {
        static {
            route 0.0.0.0/0 next-hop 172.20.0.2;
        }
    }
}
ISP-B {
    instance-type forwarding;
    routing-options {
        static {
            route 0.0.0.0/0 next-hop 172.20.10.2;
        }
    }
}
```

**3. Create a RIB group** (adds interface routes to the forwarding instances so they have valid next-hops):
```
[edit routing-options]
interface-routes {
    rib-group inet my-rib-group;
}
rib-groups {
    my-rib-group {
        import-rib [ inet.0 ISP-A.inet.0 ISP-B.inet.0 ];
    }
}
```

---

## Layer 2 Bridging and VLANs

### Service Provider Switching Platforms

**802.1q Limitations:**
- Only 12 usable bits in the VLAN tag → 4,094 usable VLANs
- Limited by VLANs, potential STP interoperability issues, and needing to learn all customer MAC addresses

### 802.1ad — Q-in-Q Tunneling (Stacked VLAN Tags)

**Terminology:**

| Term | Description |
|---|---|
| EVC | Ethernet Virtual Connection — the L2 service sold by the SP to customers |
| C-Tag | Customer Tag (Inner Tag) — any of the standard 1–4094 VLANs |
| S-Tag | Service Tag (Outer Tag) — assigns the entire customer a single VLAN attached to the outside of the frame |
| PBN | Provider Bridge Network — all SP gear participating in the L2 bridging fabric |
| PEB | Provider Edge Bridge — a PE router with bridging capability |
| S-VLAN Bridge | Interior SP devices (like a P router with bridging); only care about the S-Tag |

**Port types:**
- **Customer ports** — on PEBs; connect to the customer; where the 802.1ad tag is applied or removed
- **Network ports** — all other SP network ports that pass 802.1ad traffic

> **Limitation:** Providers still need to know customers' MAC addresses.

### Deploying Q-in-Q

**IVL (Independent VLAN Learning)** — simplest approach; access port on ingress on PEB and access port on exit using the S-Tag as the VLAN.
- Uses `family bridge`
- `bridge-domains` — a collection of VLANs/interfaces used for a particular customer

### Frame Processing

| TPID Value | Tag Type |
|---|---|
| `0x8100` | 802.1q normal VLAN tag |
| `0x88A8` | 802.1ad S-Tag |

### VLAN Operations

| Operation | Description |
|---|---|
| Push | Add the S-Tag to the frame |
| Pop | Remove the S-Tag from the frame |
| Swap | Exchange one S-Tag for another |

Additional: `pop-pop`, `pop-swap`, `swap-swap`, `push-push`

**Multiple Service Provider Bridging:**
- **VLAN Translation** — when two providers work together on an EVC, VLAN swapping ensures the S-Tag is tied to the correct customer regardless of which ASes traffic passes through

**VPLS** — modern alternative to 802.1ad using MPLS.

### Configuration Examples

**PEB interface config:**
```
interfaces {
    ge-0/0/0 {
        unit 0 {
            family bridge {
                interface-mode access;
                vlan-id 1001;
            }
        }
    }
    ge-0/0/2 {
        unit 0 {
            family bridge {
                interface-mode trunk;
                vlan-id 1001;
            }
        }
    }
}
bridge-domains {
    customer1 {
        vlan-id 1001;
    }
}
```

**S-VLAN Bridge interface config:**
```
flexible-vlan-tagging;
encapsulation flexible-ethernet-services;
unit 0 {
    family bridge {
        interface-mode trunk;
        vlan-id 1001;
    }
}
```

**S-Tag Rewrite (for multi-provider EVCs):**
```
vlan-rewrite translate {{ their_vlan }} {{ our_vlan }}
```

Full interface config (requires `vlan-id-list`, not just `vlan-id`):
```
ge-0/0/1 {
    flexible-vlan-tagging;
    encapsulation flexible-ethernet-services;
    unit 0 {
        family bridge {
            interface-mode trunk;
            vlan-id-list 2002;
            vlan-rewrite {
                translate 3001 2002;
            }
        }
    }
}
```

**Provider bridging — tunneling specific customer VLANs:**
```
flexible-vlan-tagging;
encapsulation flexible-ethernet-services;
unit 0 {
    vlan-id 2002;
    family bridge {
        interface-mode trunk;
        inner-vlan-id-list 200-201;
    }
}
```

> If multiple customers want to tunnel the same VLANs, use **virtual switching** — each customer gets their own L2 forwarding/broadcast domain (similar to how VRFs carve up routing tables).

### Validation Commands

```
show bridge mac-table
```

---

## Segment Routing

### Terminology

| Term | Description |
|---|---|
| Segment | An instruction |
| IGP Prefix Segment | |
| IGP Adjacency Segment | |
| BGP Prefix Segment | |
| BGP Peering Segment | |
| SR Global Block | |
| SR Local Block | |
| SR DB | |

Juniper SIDs start at 800k: `800k + Index value = Actual SID`

### Segment Routing over MPLS

- Segment ID == MPLS Label
- SR allows the IGP alone to signal paths — no need for IGP + LDP
- Uses IGP extensions to signal segments:
  - **OSPF** → Opaque LSA Type 10
  - **IS-IS** → Existing LSPDUs using new TLVs

### SRv6

- Uses a routing header in IPv6 header extensions
- Segments are encoded as destination IPv6 addresses
- Can tunnel through non-SRv6 devices — those devices just forward to the next SRv6-capable device by processing the IPv6 destination; non-participating devices only need to process standard IPv6 traffic

---

## Spanning-Tree Protocol

STP prevents broadcast storms on L2 networks.

### Key Terminology

| Term | Description |
|---|---|
| BPDU | Bridge Protocol Data Unit — frames exchanged between switches to determine the STP topology |
| Configuration BPDU | Standard topology information |
| TCN BPDU | Topology Change Notification — sent when a link goes down |
| Root Bridge | The elected central reference point for the STP tree |
| Designated Bridge | The bridge responsible for forwarding on a given segment |
| Port Cost | Lowest cost path to reach the root |

**Port Costs:**

| Interface | Cost |
|---|---|
| GE | 20,000 |
| 10GE | 2,000 |
| 2-GE LAG | 10,000 (1G ÷ 2) |

### Building the STP Topology

**Step 1 — Elect the Root Bridge:**
- Bridge ID = `priority.MAC address` (default: `32768.MAC`)
- Lowest Bridge ID wins
- Once elected, routers advertise the root and their cost to reach it

**Step 2 — Pick the Root Port (per bridge):**
- Lowest cost port to reach the root
- Tie-breakers: lowest Bridge ID → lowest port priority

**Step 3 — Select the Designated Port:**
- Lowest cost wins; tie broken by lowest Bridge ID

**Step 4 — Block remaining ports:**
- Any port not elected as the designated port goes into blocking state

### RSTP

Junos uses RSTP by default. Key addition: **edge ports** go immediately into forwarding state.

### Spanning-Tree Security

| Feature | Description |
|---|---|
| BPDU Guard | If an edge port receives a BPDU, put it in blocking state |
| Loop Guard | Protects against unidirectional link failures |
| Root Guard | Prevents unauthorized devices from becoming root |

### Operational Commands

```
show spanning-tree bridge detail
```

---

## IPv6

### IPv4 vs. IPv6 Highlights

- IPsec available by default
- DAD (Duplicate Address Detection)
- MTU discovery

### Address Format

- 128 bits; 8 groups of 4 hex characters (hextets)
- Leading zeros in each hextet can be omitted
- A single run of consecutive all-zero hextets can be replaced with `::` (once per address)

### Address Classes

| Prefix | Type |
|---|---|
| `2000::/3` | Global unicast |
| `FC00::/7` | Unique local (ranges FCxx–FDxx) |
| `FE80::/10` | Link-local (direct neighbor communication / NDP) |
| `FF00::/8` | Multicast |
| `FF02::5` | OSPF all-routers multicast |

### Where IPv6 Addresses Come From — NDP

1. Device boots → assigns itself a link-local address (`FE80::MAC`)
2. Sends **Neighbor Solicitation (NS)** to find neighbors
3. Reachable device replies with **Neighbor Advertisement (NA)**
4. Results: DAD is performed and next-hop addresses are learned
5. **Router Solicitation (RS) + Router Advertisement (RA)** — to learn what global unicast address to use

### Address Assignment Methods

**SLAAC (Stateless Address Autoconfiguration)**
- When a prefix is received via RA, the device generates the host bits itself, then performs DAD
- Can use **EUI-64** — pads a 48-bit MAC to 64 bits for the host portion
- Does not solve the DNS server problem

**DHCPv6 (Stateful)** — works like traditional DHCP

**Hybrid (Autoconfig)** — SLAAC for address + DHCPv6 just for options (e.g., DNS server)

### Configuration

```
# EUI-64 autoconfiguration
set interface ge-0/0/0.0 family inet6 address 2012:db8::/64 eui-64

# Stateful DHCPv6 client
set unit 0 family inet6 dhcpv6-client req-option dns-server
set unit 0 family inet6 dhcpv6-client client-identifier duid-type duid-ll
set unit 0 family inet6 dhcpv6-client client-ia-type ia-na
# ia-na = permanent address; duid-ll = use link-local when talking to DHCP server
```

### IPv6 with IGPs

**IS-IS** — configured identically to IPv4 due to IS-IS extensibility.

**OSPFv3** — created to extend OSPF for IPv6:
- Uses LSA types 8 and 9
- Sends packets using link-local addresses to OSPF multicast addresses
- Requires a manually configured Router ID (32-bit value)

```
set protocols ospf3 area 0 interface ge-0/0/0.0
```

---

## Tunnels

### IP-IP Tunnels

- Adds an additional 20-byte header with IP info in front of the inner header
- Outer addresses = tunnel endpoints; inner addresses = original sender/receiver
- TTL in the original header is incremented at each hop
- Can only tunnel IP traffic
- Interface name: `ip-0/0/0`

### GRE (Generic Routing Encapsulation)

- Outer header + GRE shim header = **24 bytes** total (20-byte IP header + 4-byte GRE shim)
- Shim header tells the receiver what protocol is being encapsulated
- Can tunnel IPv6, MPLS, multicast, etc.
- Interface name: `gr-0/0/0`
- Can bridge IPv4 over IPv6 (or vice versa), and L2 traffic over L3 fabrics
- GRE can tunnel multicast traffic, enabling IGP neighbor discovery across the tunnel

Both GRE and IP-IP are **stateless**.

### Tunnel Configuration

**Configure FPC/PIC for tunnel services:**
```
set chassis fpc 0 pic 0 tunnel-services bandwidth 1g
```

**IP-IP tunnel — full example:**
```
# VMX 1
set ge-0/0/0 unit 0 family inet address 100.1.1.1
set interfaces ip-0/0/0 unit 0 tunnel source 100.1.1.1
set interfaces ip-0/0/0 unit 0 tunnel destination 200.2.2.2
set interfaces ip-0/0/0 unit 0 family inet 172.16.1.1/24

# VMX 2
set ge-0/0/0 unit 0 family inet address 200.2.2.2
set interfaces ip-0/0/0 unit 0 tunnel source 200.2.2.2
set interfaces ip-0/0/0 unit 0 tunnel destination 100.1.1.1
set interfaces ip-0/0/0 unit 0 family inet 172.16.1.2/24
```

**GRE bridging L2 over L3 (requires virtual-switch routing instance):**
```
set gr-0/0/0 unit 0 family bridge interface-mode trunk
set gr-0/0/0 unit 0 family bridge vlan-id-list 100
set gr-0/0/0 unit 0 family bridge core-facing
```

---

## High Availability

### LAGs and MC-LAGs

**LACP (Link Aggregation Control Protocol — 802.3ad)**

> Remember: **802.1ad** = Q-in-Q, **802.3ad** = LACP

- Benefits: automatic failover, no manual intervention required, redundancy, cost savings
- Hashing uses src/dst MAC addresses to assign flows to interfaces
- LACPDUs sent every **1 second** (fast) or every **30 seconds** (slow)
- After 3 missed PDUs, the link is removed from the LAG

```
# Required on all platforms
set chassis aggregated-devices ethernet device-count 1

# EX Series
set interfaces ge-0/0/0 gigether-options 802.3ad ae0

# Verify
show lacp status
# "collecting and distributing" = receiving and sending LACPDUs

# MX Series
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 unit 0 family bridge interface-mode trunk vlan-id-list 2002
```

### Graceful Restart (GR)

- Devices signal each other to identify GR support
- When a process restarts, neighbors are notified to maintain adjacency and routes to the restarting router

```
set routing-options graceful-restart
show ospf overview    # Verify GR is enabled
```

### Graceful Routing Engine Switchover (GRES)

- Chassis redundancy when two REs are installed
- `re0` = primary, `re1` = secondary
- REs sync interface state and kernel info
- After 2s of no comms, backup RE takes over
- Maintains the RE but still requires reconvergence

```
set chassis redundancy graceful-switchover
show system switchover
```

### Nonstop Active Routing (NSR)

- Synchronizes the control plane between master and backup REs
- Replacement for graceful restart; requires GRES

```
set routing-options nonstop-routing
set system commit synchronize
show task replication    # Verify NSR is working
```

### Unified ISSU (In-Service Software Upgrade)

- Utilizes both GRES and NSR

```
request system software in-service-upgrade /image reboot
```

### BFD (Bidirectional Forwarding Detection)

- Lightweight, low-overhead protocol for fast failure detection (sub-second, millisecond range)
- Standard routing protocol timers (OSPF, BGP) are often too slow
- Sends control packets at high frequency; declares session "down" after a configured number of missed packets, immediately notifying the routing protocol
- Protocol-independent — can serve OSPF, IS-IS, BGP, and static routes simultaneously

```
set protocols ospf area 0 interface ge-0/0/0 bfd-liveness-detection
```

### Nonstop Bridging (NSB)

- L2 HA feature for dual-RE platforms
- Synchronizes L2 protocol state (STP, RSTP, LLDP) between active and backup REs
- Prevents STP loops or topology recalculations during RE failover
- **Prerequisites:** Dual REs + GRES enabled

```
set chassis redundancy graceful-switchover
set protocols layer2-control nonstop-bridging
```

### VRRP (Virtual Router Redundancy Protocol)

- Open-standard FHRP providing default gateway redundancy
- Groups multiple physical routers into a single "virtual" router
- Uses multicast address `224.0.0.18` for advertisements
- Group ID (VRID): 8-bit value (1–255)

**Master/Backup Election:**

| Metric | Rule |
|---|---|
| Priority | Default 100; highest wins |
| IP Address | Tie-breaker; highest physical IP wins |
| Preemption | Enabled by default |
| IP Address Owner | If VIP == physical IP, that router must use priority 255 and is always Master |

**Operational mechanics:**
- Virtual MAC format: `0000.5e00.01XX` (XX = hex Group ID)
- Upon Master failure, new Master sends a **Gratuitous ARP (GARP)** to redirect L2 traffic
- Advertisement interval: **1 second** (default)
- Master Down Timer: `3 × Advertisement Interval + Skew Time`

**Versions:**
- VRRPv2
- VRRPv3 — supports sub-second timers and IPv6

### MC-LAG

Provides device redundancy for a customer while allowing them to use standard LACP.

| Term | Description |
|---|---|
| ICL | Inter-Chassis Link — physical link between MC-LAG peers |
| ICCP | Inter-Chassis Control Protocol |

**State modes:**
- **Active-Standby** — one device handles traffic; other waits for health checks to fail
- **Active-Active** — both devices process traffic simultaneously

---

## RIB Groups

### The "Why" — Route Sharing

- Allows a protocol (OSPF, IS-IS, BGP, or Static) to insert its calculated routes into multiple tables simultaneously as they are learned
- Useful for moving routes from one table (e.g., `inet.0`) to another (e.g., `test.inet.0`) without a full logical system or complex instance-import policies

### Configuration

Defined at `[edit routing-options]`, then applied under the specific protocol.

```
routing-options {
    rib-groups {
        MOVE-ROUTES {
            import-rib [ inet.0 test.inet.0 ];
            import-policy SELECTIVE-PREFIXES;
        }
    }
}
```

- **Primary RIB** — the first table listed; must be where the protocol naturally resides
- **Secondary RIBs** — subsequent tables where routes are "shared"

**Interface routes** — apply the RIB group under:
```
routing-options interface-routes rib-group inet {{ name }}
```

### Import Policies with RIB Groups

- An `import-policy` inside the RIB group filters what gets placed into the **secondary** tables
- It does not necessarily filter what goes into the primary table

### RIB Groups in MPLS/VPNs

Commonly used for populating `inet6.0` with routes learned via BGP in a labeled-unicast environment (e.g., 6PE/6VPE).

---

## L3VPN Traffic Flow

### Key Routing Tables

| Table | Role | Contents |
|---|---|---|
| `instance-name.inet.0` | The Customer View | Routes learned from the CE (via BGP, OSPF, or static) |
| `bgp.l3vpn.0` | The Control Plane | Master VPN table; all VPNv4 routes (with RDs) |
| `inet.3` | The Transport Path | Egress loopbacks of other PEs and the MPLS labels to reach them |
| `mpls.0` | The Forwarding Engine | Actual label-switching instructions (Swap, Push, Pop) |

### Packet Walk: CE-1 to CE-2

**Ingress PE (receiving the packet):**
1. IP packet arrives from CE on an interface bound to the customer VRF instance
2. PE looks up the destination in `CUST1.inet.0` → finds next-hop is the remote PE's loopback
3. Prepares two labels:
   - **Service Label (inner)** — from `bgp.l3vpn.0`; tells remote PE which VRF this belongs to
   - **Transport Label (outer)** — from `inet.3`; tells the network how to reach the remote PE
4. Pushes both labels and sends into the core

**P-Router (transit):**
1. Receives packet with a label stack
2. Looks only at `mpls.0` for the top (transport) label — has no VPN awareness
3. Performs a label swap and passes along the LSP

**Egress PE (delivering the packet):**
1. After P-routers pop the outer label (PHP), receives the packet with only the inner (service) label
2. Looks up in `mpls.0` → "Pop this label and look at `CUST1.inet.0`"
3. Final IP lookup in the VRF table → forwards raw IP packet to the CE

### Why `inet.3` Is the "Secret Sauce"

BGP refuses to use a route if it can't find a path to the BGP next-hop.
- `inet.0` usually only has IGP routes (no labels)
- `inet.3` specifically stores labels provided by LDP or RSVP

Junos performs a **recursive lookup**: finds the destination in the VRF, then checks `inet.3` for a valid MPLS tunnel to get there. If `inet.3` is empty (e.g., LDP isn't running), VPN routes will stay hidden or inactive.

---

## OSPF

### Overview

Each OSPF router floods LSAs throughout the AS or area describing its attached interfaces and routing metrics. All routers use this to calculate the least-cost path to each network.

**Default preferences:**
- OSPF internal routes: `10`
- OSPF AS external routes: `150`

### Link-State Database (LSDB)

- Within a single area, all participating routers have **identical LSDBs**
- Also called the "topological database"

### OSPF Packet Types

| Type | Name | Purpose | Key Info |
|---|---|---|---|
| 1 | Hello | Discovers neighbors, elects DR/BDR, maintains adjacencies | Default 10s; multicast `224.0.0.5` |
| 2 | Database Description (DBD) | Exchanges "table of contents" of the LSDB | MTU mismatch here → stuck in ExStart |
| 3 | Link State Request (LSR) | Requests specific LSAs found in the DBD | Sent during Loading state |
| 4 | Link State Update (LSU) | Carries the actual LSAs (Types 1–7) | Sent in response to LSR or during topology change |
| 5 | Link State Ack (LSAck) | Confirms receipt of an LSU | Required because OSPF runs directly over IP (Protocol 89) |

### Router ID

- Highest RID becomes the primary router (handles LSDB synchronization)
- Configuration priority: explicit config → highest active loopback IP → highest physical IP
- **Best practice:** set explicitly

```
set routing-options router-id 4.4.4.4
```

**Hello packet fields that must match to form an adjacency:**
- Net mask of the link
- Hello interval
- Dead interval
- Options (e.g., stub area)

### Adjacency States

| State | Description | Troubleshooting Note |
|---|---|---|
| Down | No Hellos received | Check physical/datalink, firewall filters |
| Init | Hello sent; my RID isn't in neighbor's list yet | One-way communication; check firewall filters |
| 2-Way | Bidirectional communication; both see each other | DR/BDR election happens here; DROther routers stay here with each other |
| ExStart | Negotiating master/slave for DB exchange | **MTU mismatch** — most common cause of being stuck here |
| Exchange | Trading DBD packets | Also affected by MTU or corrupted packets |
| Loading | Comparing DBDs; requesting missing LSAs | Hangs here → check memory/CPU exhaustion or packet loss |
| Full | LSDBs 100% synchronized | Success — ready to run SPF |

### DR and BDR

- **Designated Router (DR)** — establishes adjacency with all other routers on a shared segment
- **Backup DR (BDR)** — takes over if DR fails
- Election based on **priority** (0–255, default 128) then RID — higher wins
- DR/BDR reach `Full` with everyone; DROthers stay in `2-Way` with each other (normal/healthy)
- Configuring `link-type p2p` skips the DR election and can save up to 40 seconds on adjacency formation (also eliminates Type 2 LSAs)
- Election persists until OSPF processes are restarted

### OSPF Router Types

| Type | Description |
|---|---|
| Internal Router | All links within a single area |
| Backbone Router | Any router with a link in Area 0 |
| ABR (Area Border Router) | OSPF router with links in two areas |
| ASBR (AS Boundary Router) | Injects routing information from outside OSPF |

### OSPF Area Types

| Area Type | Type 3 (Inter-area) | Type 5 (External) | Use Case |
|---|---|---|---|
| Standard | Yes | Yes | Default; supports ASBRs and all LSA types |
| Backbone (Area 0) | Yes | Yes | Core of OSPF domain; all areas must connect here |
| Stub | Yes | No | Replaces Type 5s with a default route to save memory |
| Totally Stubby | No | No | Replaces Type 3s and Type 5s with a single default route |
| NSSA | Yes | No | Allows internal ASBR to inject Type 7s; no Type 5s |
| Totally NSSA | No | No | Same as NSSA, but also blocks Type 3s (replaced by default route) |

### LSA Types

| Type | Name | Originated By | Flooding Scope | Notes |
|---|---|---|---|---|
| 1 | Router | Every Router | Local area only | Describes router and its links; B-bit = ABR, E-bit = ASBR |
| 2 | Network | DR | Local area only | For multi-access segments; lists all attached routers |
| 3 | Summary | ABR | Inter-area (domain) | Advertises prefixes between areas; **re-generated by every ABR it touches** |
| 4 | ASBR Summary | ABR | Inter-area (domain) | Provides route/metric to reach an ASBR in a different area |
| 5 | AS-External | ASBR | Domain-wide | External routes redistributed into OSPF; dropped by all Stub/NSSA areas |
| 7 | NSSA External | ASBR (in NSSA) | NSSA area only | External routes in NSSA; translated to Type 5 by ABR |

**Opaque LSA Family (Types 9, 10, 11)** — "shipping container" LSAs; OSPF carries them without caring about contents:

| Type | Scope | Common Use |
|---|---|---|
| 9 | Link-Local | Graceful Restart / LLIs |
| 10 | Area-Local | Traffic Engineering (carries bandwidth, color, delay for RSVP-TE) |
| 11 | AS-Wide | AS-Wide data (rarely used) |

### Key LSA Study Notes

- **Type 4 Mystery:** Only needed if the ASBR is in a different area. In the same area as the ASBR, use its Type 1 LSA directly. The ABR generates a Type 4 as a proxy: "I know you can't see the ASBR because it's in another area — here's how to find it."
- **NSSA P-bit:** When an ASBR sends a Type 7, it sets the Propagate bit. If the ABR sees this, it knows it's responsible for Type 7 → Type 5 translation.
- **Forwarding Address (FA):** On Type 5 and Type 7 LSAs — if `0.0.0.0`, traffic goes to the ASBR; if a specific IP, traffic follows the path to that address.
- **"Totally" = block Types 3, 4, and 5.** NSSA areas: block Type 5 (Type 7 allowed). Totally NSSA: block Types 3, 4, 5 (Type 7 allowed).
- **Split Horizon Rule:** An ABR only accepts and floods a Type 3 LSA if received from Area 0. This is why all non-backbone areas must connect directly to Area 0.
- **E1 vs E2:** E1 adds internal path cost to the external seed metric; E2 keeps the same metric throughout the domain. **E1 always wins over E2 for the same destination**, regardless of numerics — OSPF prefers the more reliable cost calculation.
- **Type E2 is the Junos default** for redistributed routes.

### Common Adjacency Problems

| Problem | Checklist |
|---|---|
| No neighbor detected | Check physical/datalink connectivity; mismatched IP subnet/mask, area, area type, authentication, hello/dead timers, network type |
| Stuck in ExStart | Check MTU settings |
| Stuck in 2-Way | Expected behavior for a DROther neighbor |

### Securing OSPF

- MD5 hashed key to authenticate Hello packets
- Mark interfaces as **passive** to advertise them without forming adjacencies
- Best practice: set all interfaces passive, then explicitly enable the ones that should form neighborships

### Miscellaneous Options

- `prefix-export-limit` — limit the number of external routes accepted into OSPF
- Link cost formula: `cost = reference-bandwidth / interface-bandwidth` (default ref-bandwidth = 100 Mbps)
- BFD for fast link failure detection

### Operational Commands

```
show ospf neighbor
clear ospf neighbor      # Reset a current neighbor
show ospf overview       # View general OSPF status including GR
show route protocol ospf
```

---

## IS-IS

### Terms

| Term | Description |
|---|---|
| ES (End System) | Originates packets (host) |
| IS (Intermediate System) | Passes packets (router) |
| IS-IS | Traffic between intermediate systems |

IS-IS runs the **Dijkstra SPF algorithm** and uses a link-state database.

### PDU Types

| PDU | Name | Sent By | Network Type | Purpose |
|---|---|---|---|---|
| IIH | IS-IS Hello | All Routers | LAN or P2P | Establishes and maintains adjacencies |
| LSP | Link State PDU | All Routers | All | The "LSA" of IS-IS; carries routing info in TLVs; flooded throughout the level |
| CSNP | Complete Sequence Number PDU | DIS (on LAN) | LAN or P2P | "Table of Contents" for the LSDB; DIS sends periodically (default 10s) |
| PSNP | Partial Sequence Number PDU | Any Router | LAN or P2P | Requests missing LSPs or acknowledges receipt (on P2P links) |

**IIH sub-types:**
- L1 LAN IIH — Level 1 routers on multi-access networks
- L2 LAN IIH — Level 2 routers on multi-access networks
- P2P IIH — point-to-point links (single format for both levels)

**LSP sub-types:**
- L1 LSP — local area routing info
- L2 LSP — backbone routing info; includes sequence number, checksum, and remaining lifetime

### TLV Types

| TLV | Name | Primary Usage |
|---|---|---|
| 1 | Area Addresses | Adjacency formation |
| 22 | Extended IS Reachability | Wide metrics for neighbors |
| 129 | Protocols Supported | IPv4/IPv6 capability |
| 135 | Extended IP Reachability | Wide metrics for IPv4 prefixes |
| 236 | IPv6 Reachability | IPv6 prefix advertisements |
| 242 | Router Capability | Advertising SR/TE features |

### Levels and Areas

- A single AS can be divided into smaller groups (areas)
- **Level 1 ISs** — route within an area or toward a Level 2 router
- **Level 2 ISs** — route between areas and toward other ASes
- **DIS (Designated Intermediate System)** — similar to the DR in OSPF

### `show isis adjacency` Output Reference

```
root@R2-P> show isis adjacency
Interface             System         L State         Hold (secs) SNPA
ge-0/0/1.0            R4-P          ! 2 Up                     8  50:0:0:4:0:3
ge-0/0/2.0            R1-PE         ! 1 Up                    23  50:0:0:1:0:2
```

| Field | Description |
|---|---|
| Interface | Local interface where the neighbor was discovered |
| System | System ID or hostname of the neighbor |
| L | Level — 1 (intra-area) or 2 (inter-area) |
| State | Up / Down / Initialize / Reject |
| Hold | Dead timer; counts down to next expected Hello |
| SNPA | MAC address of the neighbor's interface (on Ethernet) |
| `!` | Indicates neighbor is the DIS |

### IS-IS vs. OSPF Key Differences

- IS-IS uses **wide-metrics** to support TE extensions and larger metric values (up to 16,777,215 vs. 6-bit standard)
- IS-IS pads Hello packets to the full MTU — MTU mismatches cause adjacency failures
- IS-IS has native IPv6 support via extensible TLVs; OSPFv3 required a separate protocol

```
[edit protocols isis]
set level 2 wide-metrics-only
```

---

## BGP

### BGP Basics

- **Autonomous System** — a set of routers under the same administration
- Maintains a **Network Layer Reachability Information (NLRI)** database
- Uses **TCP port 179** for reliable connectivity
- Neighbors must be **explicitly configured** (unlike IGPs with auto-discovery)

**Use cases:**
- Portable IP ranges
- Getting full benefit of multi-transit

### BGP Neighbor States

| State | Description |
|---|---|
| Idle | Initial state; waiting for start event. If stuck here: check neighbor reachability |
| Connect | Waiting for TCP session; if successful → OpenSent; if not → Active |
| Active | Actively trying to initiate TCP connection; if successful → OpenSent |
| OpenSent | TCP up; OPEN message sent; waiting for reply |
| OpenConfirm | Waiting for keepalive or notification; if hold-timer expires → Idle |
| Established | Exchanging UPDATE, NOTIFICATION, and KEEPALIVE messages |

> **Active state** typically indicates a configuration mismatch — wrong AS, wrong IP, or no route to the neighbor.

### BGP Message Types

| Type | Purpose |
|---|---|
| Open | Sent once TCP handshake completes; initiates the BGP session; contains neighbor info and negotiated options |
| Update | Transports routing info (with attributes) and/or withdrawn routes |
| Keepalive | Resets the hold-timer; just the 19-byte header with no data |
| Notification | Signals an error; BGP session is closed upon receipt |
| Refresh | Soft-clears the session; allows peer to re-advertise routes (useful for MPLS VPNs) |

Fixed header size: **19 bytes**

### BGP Attributes — Next-Hop

- By default, IBGP peers **do not change the next-hop** for routes received from EBGP peers
- Reachability to the next-hop is required to use the route
- Solutions:
  - `next-hop self` on IBGP peers
  - Advertise the external interface into the IGP using the `passive` option

### BGP Path Selection (in order)

For a route to be evaluated: must have a valid next-hop and the lowest route preference/weight.

| Step | Attribute | Rule |
|---|---|---|
| 1 | **Local Preference** | Highest wins |
| 2 | **AIGP** (Accumulated IGP) | IGP metric summed across ASNs; lowest wins |
| 3 | **AS-Path** | Fewest hops wins; can be manipulated via AS-path prepending |
| 4 | **Origin Code** | I (internal) > E (EGP) > ? (unknown/redistributed) |
| 5 | **MED** (Multi-Exit Discriminator) | Lowest wins |
| 6 | **IBGP vs. EBGP** | EBGP routes preferred |
| 7 | **IGP Metric** | Lowest cost to BGP next-hop wins |
| 8 | **Oldest Path** | Oldest route preferred (prevents flapping) |
| 9 | **Router ID** | Lowest advertising Router ID preferred |
| 10 | **Cluster List** | Shortest cluster path wins |
| 11 | **IP Address** | Lowest peer IP preferred |

### IBGP vs. EBGP

- **EBGP** — session between routers with different ASNs
- **IBGP** — advertises local routes and EBGP-learned routes to internal peers; requires a **full mesh** (IBGP routes are not re-advertised to other IBGP peers to prevent loops)

**IBGP scaling options:**
- Route Reflectors
- Confederations
- Or both

### Configuration Basics

- BGP configuration must be inside a **group** (Junos-specific hierarchy)
- Settings inherit downward: `[edit protocols bgp]` → group → individual neighbor
- `peer-as` — defines the remote AS
- `type internal` / `type external` — changes default TTL and next-hop processing behavior

**Key options:**
- `next-hop-self` — ensures internal routers can reach the exit point
- `authentication-key` — MD5 to secure the TCP session
- `multihop` — for EBGP sessions not on the same subnet (e.g., loopback-to-loopback)
- `multipath` — installs multiple equal-cost paths

**Default policies:**
- Import: Accept all BGP routes
- Export: Send all active BGP routes (and nothing else)

### Operational Commands

```
show bgp summary                              # Check state of all sessions
show bgp neighbor {{ IP }}                    # Capabilities, hold times, error codes
show route receive-protocol bgp {{ IP }}      # What neighbor sends before import policy
show route advertising-protocol bgp {{ IP }} # What you send after export policy
```

---

## MPLS

### Terminology

| Term | Description |
|---|---|
| LSR | Label Switching Router — any router with MPLS configured |
| LSP | Label Switched Path |
| CE | Customer Edge Router — customer device connecting to the ISP |
| PE | Provider Edge Router — ISP router accepting customer traffic |
| P Router | Transit/provider router interior to the network |
| Ingress LSR | First router (pushes label) |
| Egress LSR | Last router (pops label) |
| Push | Add an MPLS label to a packet |
| Swap | Replace one label with another |
| Pop | Remove the MPLS label |
| PHP | Penultimate Hop Popping — the P router before the PE pops the label, so the PE only needs one IP lookup |
| FEC | Forward Equivalence Class — a group of destinations sharing the same path through the network |

### MPLS Label Stack

- **S-bit (Stack bit):** `0` = not the last label; `1` = last label in the stack
- Default action for LSPs is **penultimate-hop popping**
- By default MPLS does not allow fragmentation

```
set protocols mpls path-mtu allow-fragmentation
set protocols mpls path-mtu rsvp mtu-signaling
```

### LDP (Label Distribution Protocol)

- Does **not** support traffic engineering
- Builds a full mesh between all LDP-speaking devices — every potential LSP is created
- Relies on the IGP for route failover and loop prevention
- Primarily used for IBGP mesh

**Discovery process:**
1. Sends Hello packets to multicast address `224.0.0.2` on UDP port 646
2. Transitions to TCP on port 646
3. Once session is up, prefix info is exchanged
4. By default, only **loopback addresses** create LSPs

**Validation:**
```
show ldp neighbor
show ldp interface
show ldp session
show ldp database session 192.168.101.1
traceroute mpls ldp 192.168.101.3 no-resolve
```

### RSVP

- Relies on an IGP to be running
- Supports explicit route objects and bandwidth allocations
- Does **not** dynamically construct LSPs

**Terms:**

| Term | Description |
|---|---|
| CSPF | Constrained Shortest Path First — calculates paths with user-defined constraints |
| PATH packet | Request to create a label-switched path (Ingress → Egress) |
| RESV packet | Reservation packet sent upstream (Egress → Ingress); carries the label and bandwidth reservation |
| RRO | Record Route Object — records devices along the path |
| LIB | Label Information Base |
| TED | Traffic Engineering Database |

Default action: **penultimate hop pop**

**Additional LSP options:**
- `corouted-bidirectional`
- Authentication
- `ultimate-hop-popping`
- `oam bfd-liveness-detection minimum-interval`

### CSPF and Traffic Engineering

- Runs SPF with user-defined constraints to create EROs (Explicit Route Objects)
- **TED (Traffic Engineering Database)**:
  - **IS-IS** — shares additional link info via new TLVs; TED only populated with info from the configured level
  - **OSPF** — uses Type 10 (Opaque) LSAs; TED only within the area (Type 10 LSAs do not cross areas by default)

```
# Enable OSPF TE
[edit protocols ospf]
set traffic-engineering

# Enable IS-IS wide metrics (required for TE)
[edit protocols isis]
set level 2 wide-metrics-only
```

**CSPF tie-breakers:**
- `least-fill` — takes the least loaded path
- `most-fill` — takes the most loaded path

**Admin Groups (Colors)** — 32-bit value; allows operators to group interfaces for use in SPF path calculations:
- Define color-to-bit mappings under `protocols mpls admin-groups`
- Apply colors as constraints in LSP config

### Validation Commands

```
show mpls lsp
show mpls lsp ingress name {{ lsp-name }} extensive
show rsvp interface
```

**Example output:**
```
root@lumen-sf-pe1> show mpls lsp
Ingress LSP: 1 sessions
To              From            State Rt P     ActivePath       LSPname
172.16.0.5      172.16.0.1      Up     0 *     via-dallas       ToCust1nyc
Total 1 displayed, Up 1, Down 0
```

---

## Practice Questions

**1.** When configuring an L3VPN, which BGP table stores customer-specific routes before they are converted into VPN-IPv4 routes?

- a. `bgp.l3vpn.0`
- b. `inet.0`
- c. `mpls.0`
- **d. `instance-name.inet.0` ✓**

---

**2.** Which BGP extended community controls which PE routers import a specific VPN-IPv4 route?

- a. Originator ID
- b. Site-of-Origin (SoO)
- **c. Route Target (RT) ✓**
- d. Route Distinguisher (RD)

---

**3.** In RSVP-TE, what is the primary purpose of the Record Route Object (RRO)?

- a. Force the LSP to follow a strictly defined list of hops
- **b. Provide loop detection and a history of the path taken ✓**
  - *The RRO records hops traversed, allowing the ingress router to see the physical path and preventing loops.*
- c. Request a specific bandwidth reservation
- d. Signal admin groups (colors) for the LSP

---

**4.** Which OSPF LSA type advertises external routes redistributed from another protocol?

- a. Type 3
- b. Type 7 *(exclusive to NSSA; must be converted to Type 5 to leave the area)*
- **c. Type 5 ✓** *(generated by ASBRs; flooded throughout the OSPF domain)*
- d. Type 1

---

**5.** What happens when CSPF fails to find a path meeting an LSP's constraints?

- a. The router automatically reduces the bandwidth requirement
- b. The LSP is established using LDP instead of RSVP
- c. The LSP falls back to the standard IGP shortest path *(standard RSVP LSPs do not drop constraints to follow IGP unless explicitly configured)*
- **d. The LSP remains down and the router logs an error ✓**

---

**6.** Which IS-IS PDU type is equivalent to an OSPF Hello packet?

- **a. IIH ✓** *(IS-IS Hello — discovers and maintains adjacencies)*
- b. CSNP
- c. PSNP
- d. LSP

---

**7.** In VPLS, what is the purpose of the Split Horizon rule?

- a. Limit the number of MAC addresses learned
- b. Ensure broadcast traffic is dropped at ingress PE
- c. Allow redundant CE-to-PE paths
- **d. Prevent loops by not forwarding traffic from one pseudowire to another ✓**
  - *In full-mesh VPLS, a PE assumes traffic received over a pseudowire has already reached all other PEs.*

---

**8.** Which command shows labels assigned by LDP for a specific prefix?

- a. `show ldp session`
- **b. `show ldp database` ✓** *(displays the LIB — labels learned from each LDP neighbor)*
- c. `show route table inet.3`
- d. `show mpls interface`

---

**9.** What is the function of the BGP `as-override` statement in an L3VPN?

- a. Allows a PE to accept its own AS number in the AS Path
- b. Hides the SP's AS from the customer
- **c. Replaces the customer's AS number with the Provider's AS number in the AS Path ✓**
  - *Used when multiple customer sites use the same AS number — prevents BGP from rejecting routes due to loop detection.*
- d. Forces the router to ignore the AS Path length entirely

---

**10.** Which RSVP message is sent by the egress router to actually reserve resources and distribute a label?

- a. PATH
- b. RESVCONF
- **c. RESV ✓** *(flows upstream from tail-end to head-end, carrying the label and bandwidth reservation)*
- d. PATHERR

---

**11.** What is the primary difference between a "Strict" and "Loose" hop in an RSVP ERO?

- a. Strict hops require bandwidth; loose hops do not
- **b. Strict hops must be directly connected; loose hops can be multiple hops away ✓**
  - *Strict = specific next-door neighbor; Loose = IGP finds the path to the next specified node.*
- c. Loose hops are ignored if they cause a routing loop
- d. Strict hops use LDP; loose hops use RSVP

---

**12.** What is the default priority for an LSP not explicitly configured with setup or hold priority?

- a. 0
- **b. 7 ✓** *(Junos: 7 = lowest priority / easiest to preempt; 0 = highest priority)*
- c. 100 *(not a valid RSVP priority value — range is 0–7)*
- d. 1

---

**13.** When troubleshooting an IS-IS adjacency that won't form, which is a common cause?

- **a. Mismatched MTU on the link ✓**
  - *IS-IS pads Hello packets to the full MTU; smaller MTU on one side drops the larger Hello.*
- b. Different OSPF Area IDs
- c. BGP synchronization being disabled
- d. AS number mismatch

---

**14.** What is the role of a Label Edge Router (LER) in an MPLS network?

- a. Provide high-speed switching for the provider backbone
- **b. Push or pop labels as traffic enters or leaves the MPLS domain ✓**
  - *LERs are the ingress/egress points — converting IP packets to/from MPLS.*
- c. Only swap labels on incoming packets
- d. Manage BGP peerings for all core routers

---

**15.** Which of the following is required for BGP to resolve a next-hop learned via an MPLS LSP?

- **a. The `inet.3` routing table must contain a path to the next-hop ✓**
  - *Junos uses `inet.3` specifically to resolve BGP next-hops over LDP or RSVP LSPs.*
- b. A direct physical connection to the next-hop
- c. OSPF configured with `traffic-engineering` enabled
- d. BGP session configured with `multihop`

---

**16.** In an L3VPN, what is the purpose of the VPN Label (inner label) in the MPLS header?

- **a. To identify the specific VRF and egress interface on the tail-end PE ✓**
  - *The inner label tells the receiving PE which customer instance the packet belongs to.*
- b. To provide end-to-end encryption for the customer
- c. To guide the packet through the provider core
- d. To determine the CoS priority of the packet

---

**17.** Which BGP path attribute prevents loops between different Autonomous Systems?

- a. Local Preference
- b. Community
- **c. AS Path ✓** *(a router rejects any update containing its own AS number)*
- d. Cluster List

---

**18.** What is the default OSPF Hello interval on a point-to-point interface in Junos?

- **a. 10 seconds ✓** *(standard default for P2P and Broadcast interfaces)*
- b. 5 seconds
- c. 30 seconds
- d. 1 second

---

**19.** Which IS-IS PDU type requests a missing LSP from a neighbor on a P2P link?

- a. CSNP
- b. LSP PDU
- **c. PSNP ✓** *(on P2P links, PSNPs acknowledge received LSPs or request missing ones)*
- d. IIH PDU

---

**20.** If you change the OSPF reference bandwidth to 100G (100,000 Mbps), what is the calculated cost for a 10 Gbps interface?

- a. 1
- **b. 10 ✓** *(Cost = 100,000 / 10,000 = 10)*
- c. 100
- d. 1000

---

**21.** Which command allows exchange of labeled IPv4 unicast routes for 6PE or Inter-AS Option C?

- a. `set protocols bgp group <name> family inet-vpn unicast`
- b. `set protocols bgp group <name> family inet unicast`
- c. `set protocols bgp group <name> family mpls-signaling`
- **d. `set protocols bgp group <name> family inet labeled-unicast` ✓**
  - *Enables BGP to advertise IPv4 prefixes along with an associated MPLS label.*

---

**22.** Which OSPF LSA type advertises external routes and has AS-wide flooding scope?

- **a. Type 5 ✓** *(generated by ASBRs; flooded throughout the entire OSPF AS)*
- b. Type 4
- c. Type 3
- d. Type 7

---

**23.** Which RSVP-TE object is used for loop prevention and path recording?

- a. ERO *(specifies the path; RRO records the actual path for loop prevention)*
- b. Label Request Object
- c. Session Object
- **d. RRO ✓** *(Record Route Object — records path taken; used for loop detection and diagnostics)*

---

**24.** Under the Junos default BGP export policy, which routes are advertised to EBGP peers?

- a. Direct and static routes
- b. OSPF and IS-IS routes
- c. All routes in `inet.0`
- **d. Only active BGP routes ✓** *(Junos default: advertise all active BGP routes; nothing else)*

---

**25.** What is the result of `set protocols isis level 1 wide-metrics-only`?

- a. Disables Level 2 routing *(this command only affects Level 1 metric format)*
- b. Limits the metric value to 63
- **c. Enables TE extensions and larger metric values ✓** *(wide metrics allow values up to 16,777,215)*
- d. Forces IS-IS to use only the shortest path

---

**26.** In a Layer 3 VPN, what is the purpose of the Route Distinguisher (RD)?

- a. Determine the MPLS label for customer traffic
- **b. Make overlapping customer IP addresses unique within BGP ✓**
  - *RD is prepended to the customer's IP prefix to create a unique 96-bit VPN-IPv4 address.*
- c. Establish the BGP session between PE routers
- d. Filter routes received by the PE router

---

**27.** Which LDP message type discovers potential neighbors on a common segment?

- **a. Hello Message ✓** *(UDP Hellos sent to the all-routers multicast address)*
- b. Initialization Message *(used to negotiate session parameters after TCP is established)*
- c. Keepalive Message
- d. Address Message

---

**28.** When troubleshooting BGP, what does the "Idle" state typically indicate?

- **a. The router refused the connection or the session is administratively disabled ✓**
  - *Idle = no route to peer or session is shut down.*
- b. BGP capability negotiation failed
- c. BGP process is waiting for its keepalive timer
- d. The router is waiting for a TCP connection *(that's "Active" or "Connect")*

---

**29.** In OSPF, what is the default metric for an E1 external route?

- a. The seed metric only, regardless of internal cost
- **b. The seed metric plus the internal path cost to the ASBR ✓**
  - *E1 routes add the internal OSPF cost to the original external seed metric.*
- c. A fixed metric of 100
- d. The internal cost to the ASBR only *(doesn't account for the seed metric)*

---

**30.** Which protocol distributes the inner (service) label in a Layer 3 VPN?

- a. OSPF-TE
- b. RSVP
- **c. MP-BGP ✓** *(Multi-Protocol BGP exchanges VPNv4 routes and their associated service labels between PEs)*
- d. LDP

---

**31.** Which table on a Junos PE stores VPN-IPv4 prefixes received from other PEs via MP-BGP?

- a. `instance-name.inet.0` *(routes end up here after passing through the shared table)*
- **b. `bgp.l3vpn.0` ✓** *(primary staging area for VPNv4 routes before import into a specific VRF)*
- c. `inet.0`
- d. `mpls.0`

---

**32.** What happens to the Route Distinguisher when a VPN-IPv4 route is imported into a local VRF?

- a. Replaced by the local VRF's Route Target
- b. Kept to ensure the prefix remains unique within the VRF
- c. Modified to match the local PE's router ID
- **d. Stripped; route is converted back to a standard IPv4 prefix ✓**
  - *The RD's only purpose is to distinguish the route in the shared BGP table; once in the VRF, it returns to normal IPv4.*

---

**33.** Which BGP path attribute carries the MPLS label for a VPNv4 route in an MP-BGP update?

- a. AS Path
- b. Next Hop
- c. Community
- **d. NLRI ✓** *(In MP-BGP, the NLRI is extended to include both the prefix with RD and the MPLS label)*

---

**34.** What is the primary difference between a Route Target (RT) and a Route Distinguisher (RD)?

- a. RD is a BGP attribute; RT is part of the IP header
- b. RD controls route distribution; RT ensures prefix uniqueness
- **c. RD ensures prefix uniqueness; RT controls route distribution ✓**
  - *RD creates a unique VPNv4 address for overlapping IPs; RT (a BGP community) determines which VRFs import the route.*
- d. RD is only for L2 VPNs; RT is for L3 VPNs

---

**45.** When a PE receives a packet from a CE destined for a remote site, how many MPLS labels are typically pushed?

- a. Three labels (VPN, Transport, FRR label)
- b. One label (VPN label)
- c. Zero labels, sent as raw IP
- **d. Two labels (VPN service label and transport label) ✓**
