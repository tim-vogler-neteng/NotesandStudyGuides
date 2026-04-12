# JNCIA Study Guide

*Last Updated: 3/17/26*

---

## Table of Contents

1. [Networking Fundamentals](#networking-fundamentals)
2. [Junos OS Fundamentals](#junos-os-fundamentals)
3. [User Interfaces](#user-interfaces)
4. [Configuration Basics](#configuration-basics)
5. [Operational Monitoring and Maintenance](#operational-monitoring-and-maintenance)
6. [Routing Fundamentals](#routing-fundamentals)
7. [Routing Policy and Firewall Filters](#routing-policy-and-firewall-filters)
8. [Glossary](#glossary)

---

## Networking Fundamentals

### Function of Routers and Switches

- **Routers** use L3 information to forward packets between networks
- **Switches** use L2 info to forward packets on the LAN

### Ethernet Networks

**MAC Addresses**
- Physical address made up of 48 bits, displayed in hexadecimal format
- Broadcast address: `ffff.ffff.ffff`
- Uses MAC addresses to forward Ethernet frames

**Ethernet Frame Structure**

| Field | Description |
|---|---|
| Preamble | Tells the receiving side a frame is coming; allows synchronization |
| SFD (Start Frame Delimiter) | Signals the D-MAC is next |
| Dest MAC | MAC address of the frame's destination |
| SRC MAC | MAC address of the frame sender |
| Type | Defines the protocol inside the frame (e.g., IPv4 vs IPv6) |
| Data + Padding | Frame payload; optional padding to reach a minimum of 46 bytes |
| FCS (Frame Check Sequence) | Contains a 32-bit CRC to check for corrupted data |

### Layer 2 Addressing and ARP

**ARP (Address Resolution Protocol)**
- Operates at Layer 2
- Maps MAC addresses to IP addresses

### IPv4 Fundamentals

- 32-bit addresses
- The data unit at Layer 3 is called a **packet**

### IPv6 Fundamentals

- No broadcast traffic — **anycast** used instead
- Made up of 128 bits (8 groups of 4 hex characters)
- Leading zeros in each group can be eliminated
- Consecutive all-zero groups can be replaced with `::` (once per address)

**Example:**
```
2001:0FA7:0000:0000:00E2:0000:0000:BEEF
Becomes → 2001:FA7::E2:0:0:BEEF
```

**Link-Local Addresses**
- Every interface requires a link-local address for on-subnet communications
- Not forwarded by routers; not guaranteed to be globally unique
- **DAD (Duplicate Address Detection)** checks for uniqueness
- Assigned from `fe80::/10`, typically via stateless address autoconfiguration (SLAAC)

**Routable Addresses**
- Assigned from `2000::/3`
- Fragmentation only happens at the source node
- Header designed to be simpler and easier to process

### Subnetting and Supernetting

- Subnetting is a skill that requires practice — practice, practice, practice
- Radix trees are used to evaluate prefixes for route filters
- **Longest Match Routing** — an algorithm used by IP routers to select an entry from a routing table; selects the most specific prefix
  - Example: routing to `192.168.1.10` with both `192.168.1.0/28` and `192.168.1.0/24` in the table → router uses `192.168.1.0/28`

### Class of Service (CoS)

Allows you to divide traffic into classes and offer various levels of throughput and packet loss when congestion occurs.

### Connection-Oriented vs. Connectionless Protocols

**TCP — Connection Oriented**
- Uses the three-way handshake: SYN → SYN-ACK → ACK
- Receiving side sends ACKs after receiving segments
- Guarantees delivery
- *(Window size is beyond the scope of JNCIA)*

**UDP — Connectionless**
- Ideal for real-time communication and streaming media
- Fast; dropped packets result in degraded quality rather than failure

---

## Junos OS Fundamentals

### Software Architecture

- Each process operates in its own protected memory space
- **Two benefits of disaggregated Junos OS:**
  - Platform drivers and forwarding engine are removed from the control plane to increase performance
  - Architecture facilitates programmability through provisioning of the control plane, data path, and platform APIs

### Junos Release Types

| Release | Description |
|---|---|
| R1 | First widely distributed version |
| R2, R3 | Maintenance releases |

**Junos Version Format:** `M.nZb.s`

| Component | Meaning |
|---|---|
| M | Major release |
| n | Minor release |
| Z | Type |
| b | Build number |
| s | Spin number |

### Control and Forwarding Planes

- A rate limiter is configured by default between the control and forwarding planes
- Control traffic is given higher priority than exception traffic when the link is congested
- Internal interfaces: `fxp1`, `em1` (vs. `em0`/`fxp0` which are OOB management)

**Routing Engine (RE)**
- Maintains the routing table
- Maintains the forwarding table
- Controls/maintains chassis
- Manages the PFE
- Provides CLI or web interface

**Packet Forwarding Engine (PFE)**
- Implements services: policing, stateless FW filters, QoS
- Uses L2 and L3 forwarding tables to pass traffic

**Transit Traffic Processing**
- If a packet arrives and does not match an entry in the forwarding table, the PFE drops it and sends a "destination unreachable" ICMP reply

**Exception Traffic**
- Destined for the local system
- Needs an ICMP response

---

## User Interfaces

### CLI Modes

| Mode | Prompt | Notes |
|---|---|---|
| User mode | `>` | Standard operational mode |
| Shell mode | `%` | Reached by default when root connects; type `cli` to return to user mode |
| Configure mode | `#` | Configuration hierarchy |

### CLI Navigation

| Command | Action |
|---|---|
| `Ctrl + a` | Beginning of line |
| `Ctrl + e` | End of line |
| `Ctrl + d` | Delete character under cursor |
| `Ctrl + w` | Delete word left of cursor |
| `Ctrl + k` | Delete everything right of cursor |
| `edit "level"` | Go to a specific spot in the config hierarchy |
| `up "number"` | Move up in the config hierarchy |

### CLI Help

```
help topic interfaces address    # Written documentation on configuring interface addresses
help reference interfaces address # Syntax to configure this
help apropos snmp                # All commands containing "snmp"
```

### Filtering Output

| Pipe Command | Description |
|---|---|
| `\| match` | Show all lines containing the given string |
| `\| find` | Start output at first instance of string and show everything after |
| `\| count` | Show how many lines in the output |
| `\| last` | Display the last X lines of output |
| `\| except` | Show everything except lines with the specified string |

**Example:**
```
root@network-hub-1> show interfaces terse | count
Count: 49 lines
```

### Active vs. Candidate Configuration

- **Active configuration** — the config the device is currently using
- **Candidate configuration** — where changes are made while in config mode; becomes active upon commit

### Reverting to Previous Configurations

```
root@network-hub-1# rollback 1        # Loads the previous active config into the candidate config
root@network-hub-1# show | compare rollback 0  # Compares candidate config to current active config
```

### J-Web

- Uses the same authentication as the CLI
- Requires: `set system services web-management http` (or `https`)
- **System Identity sub-page** — configurable: hostname, root password, DNS servers, domain name

---

## Configuration Basics

### Factory-Default State

```
load factory-default
set system root-authentication plain-text-password
commit
```

### User Accounts and Login Classes

- Each user is a member of a single login class
- A login class is a named container grouping one or more permission flags

**Predefined Login Classes**

| Class | Permissions |
|---|---|
| Super-user | All permissions |
| Operator | clear, network, reset, trace, view |
| Read-only | View only |
| Unauthorized | No permissions |

### User Authentication Methods

| Method | Notes |
|---|---|
| Local database | Name and password configured individually per user |
| RADIUS | Uses UDP; encrypts the password |
| TACACS+ | Uses TCP; encrypts everything |

```
show system authentication-order
```
- Goes through the order, trying each even on rejects
- Local authentication is only used as a fallback if no response is received from other options (when not explicitly in the order)

### Interface Types and Properties

- **FPC** — Flexible PIC Concentrator
- **PIC** — Port Interface Concentrator
- **Interface naming:** `ge-{fpc}/{pic}/{port}` → e.g., `ge-0/0/0`
- When multiple IPs on an interface belong to the same subnet, use `preferred` to set which IP responds for the interface

### Configuration Groups

```
# Show config with inherited values from config groups
| display inheritance
```
- Allows separation of common config from interface-specific config

### SNMP / MIB

- **MIB** — Defines managed objects on a network device
- Designed in a hierarchical tree structure
- Can be standard or enterprise-specific

### Logging and Tracing

- By default, messages are saved to `/var/log`, including traceoptions

### Rescue Configuration

- Should contain the minimal configuration needed to allow connectivity

```
request system configuration rescue save  # Save active config as rescue
rollback rescue
commit
```

### Interface Configuration

- All config directly under `ge-0/0/0` hierarchy = **physical configuration** (MTU, LAG, speed, duplex, encapsulation, etc.)
- All config under `unit #` = **logical configuration**
- `family inet`, `family ethernet-switching` — defines the protocol family on the interface

---

## Operational Monitoring and Maintenance

### Useful Show Commands

```
show chassis routing-engine         # RE temp, CPU util, memory util, serial, uptime
show system alarms                  # Current alarms
show interfaces {{ name }}
show interfaces terse               # Interface status, protocol, and IP
show interfaces {{ name }} extensive # Errors, physical counters
monitor interface {{ name }}        # Real-time packet and byte counters
monitor interface traffic           # Real-time traffic on all interfaces
monitor traffic                     # Captures traffic headed to the RE (can save with write-file for Wireshark)
```

### Network Tools

| Tool | Notes |
|---|---|
| `ping` | Sends continuous ICMP messages to a destination |
| `traceroute` | Transmits UDP packets; receives ICMP time-exceeded replies |
| `telnet` / `ssh` | Remote access |

### Junos OS Installation and Upgrades

```
request system software add {{ image name }}   # Upgrade Junos OS
# Reboot required after upgrade
```

**Unified ISSU (In-Service Software Upgrade)**
- Upgrade between Junos releases with no disruption to the control plane
- Only supported on dual-RE platforms
- Requires Nonstop Active Routing (NSR) — runs routing daemons on the backup RE

**Steps:**
1. Enable GRES and NSR; verify REs are synced
2. Download the image
3. `request system software in-service-upgrade` on the primary RE

### Storage Operations

```
show system storage                 # Check available space
request system storage cleanup      # Free up space
request system zeroize              # Clear config and all logs
request system zeroize media        # Sanitize all storage on the device
```

### Root Password Recovery

> Requires a console connection. Can be disabled with: `set system ports console insecure`

**Steps:**
1. Reboot the system; press **Space** when prompted → enter `boot -s` for single-user mode
2. Enter `recovery` when prompted
3. Configure the root password
4. `commit and-quit` and reboot when prompted

---

## Routing Fundamentals

### Routing Tables

| Table | Purpose |
|---|---|
| `inet.0` | IPv4 unicast routes |
| `inet.1` | Multicast forwarding cache |
| `inet.3` | MPLS path info |
| `inet.4` | MSDP route entries / Multicast BGP routes for RPF checking |
| `inet6.0` | IPv6 unicast routes |

### Route Preference (Administrative Distance)

| Protocol | Preference |
|---|---|
| Direct | 0 |
| Local | 0 |
| Static | 5 |
| OSPF | 10 |
| RIP | 100 |
| BGP | 170 |

Lower values are more preferred.

### Routing Instances

A collection of routing tables, interfaces, and routing protocol parameters. Interfaces belong to the routing tables; routing protocol parameters control the information in the tables.

### Static Routing

**Valid next-hop types:**
- IP address of an interface on a neighboring router
- Egress port
- Bit bucket (`reject` / `discard`)

**Qualified Next Hop** — if the primary becomes unavailable, use a defined next hop with a higher preference value

### Dynamic Routing Protocols — Advantages

- Less administrative overhead
- Dynamically routes around failures

### OSPF

- **Link-state protocol**
- Faster reconvergence; supports larger networks; less susceptible to insufficient routing info than distance-vector protocols

**Main Objectives:**
1. Reliably flood link-state info to neighbors
2. Create a complete database of the network
3. Calculate the best path to each destination

**Key Concepts:**
- **LSAs (Link State Advertisements)** — carry topology information
- **LSDB (Link-State Database)** — stores LSAs as a series of records; identical for all routers in an area
- **Areas** — incorporate hierarchy and scalability; software can summarize routing info between areas
  - All areas must connect to **Area 0** (backbone)
  - All data traffic between areas must transit the backbone area

**Neighbor Adjacency States:**
`Down` → `Attempt` → `Init` → `2-Way` → `ExStart` → `Exchange` → `Loading` → `Full`

```
show route protocol ospf
```

### IPv6 Routing

```
# Enable IPv6 on interface (link-local IP auto-configured)
family inet6

# Configure a static IPv6 route
set routing-options rib inet6.0 static route 2001::0/20 next-hop 2001::1
# Note: link-local next-hop requires specifying the interface as well
```

**OSPFv3** — same fundamentals as OSPFv2, configured under `protocols ospf3`

---

## Routing Policy and Firewall Filters

### Default Routing Policies

**OSPF**
- Import: Accept all OSPF routes into `inet.0`
- Export: Reject everything (protocol uses flooding for local/learned routes)

**BGP**
- Import: Accept all BGP IPv4/IPv6 routes from configured neighbors
- Export: Re-advertise all active BGP routes; IBGP route-reflector rules apply

### Firewall Filters (ACLs)

**Stateless Filters**
- Do not track connections
- Evaluate each packet individually
- Must be applied on both ingress and egress

**Stateful Filters**
- Track connection state
- Only need to permit traffic in one direction

**Filter Behavior**
- Default action: **discard**
- Order of terms matters

**Match Conditions:** Numeric range, Address, Bit-field

**Terminating Actions:**

| Action | Description |
|---|---|
| `accept` | Accept the packet and continue processing |
| `discard` | Silently drop the packet; no response to source |
| `reject` | Drop the packet and send an ICMP message back to source |

**Other Actions:**

| Action | Description |
|---|---|
| `next term` | Evaluate the next term (can be used to set a policer/DSCP value first) |
| Action modifiers | `count`, `log`, `syslog`, `policer`, `forwarding-class` |

**Operational Commands:**
```
show firewall counter filter {{ filter_name }} {{ counter_name }}
```

### Policing

- Rate limiting
- Works with firewall filters to mitigate DDoS attacks

### Unicast Reverse-Path Forwarding (uRPF)

> Only enable on ports where needed — it consumes control plane resources.

**Strict Mode** — packet rejected when:
- Source address does not match a prefix in the routing table, **or**
- The interface does not expect to receive a packet with that source prefix

**Loose Mode** — packet rejected when:
- Source address does not match any prefix in the routing table

---

## Glossary

### Junos Architecture & Operations

| Term | Definition |
|---|---|
| **RE (Routing Engine)** | The "brain" — handles the control plane, runs Junos OS, manages routing tables, and controls the CLI |
| **PFE (Packet Forwarding Engine)** | The "brawn" — handles the data plane via hardware-based packet switching, filtering, and queuing |
| **Transit Traffic** | Traffic entering one port and exiting another; handled entirely by the PFE |
| **Exception Traffic** | Traffic destined for the device itself (SSH, BGP updates, ICMP); passed from PFE to RE for processing |
| **Active vs. Candidate Configuration** | Junos uses a "check-out" system — edit the candidate config; it takes effect only after a `commit` |

### Interface Terminology

| Term | Definition |
|---|---|
| **FPC (Flexible PIC Concentrator)** | A physical slot or card in a chassis (e.g., `ge-0/x/x`) |
| **MAC** | Layer 2 address used to forward frames within a broadcast domain |
| **Logical Unit** | Must define a logical unit (usually `unit 0`) on physical interfaces to assign an IP address |
| **Family** | Defines the protocol stack on an interface (`inet`, `inet6`, `mpls`) |

### Routing & Protocols

| Term | Definition |
|---|---|
| **RT (Routing Table)** | Master list of all paths learned by the RE (e.g., `inet.0` for IPv4) |
| **FT (Forwarding Table)** | Streamlined version of the RT sent to the PFE for high-speed lookups |
| **Route Preference** | Juniper's term for Administrative Distance — lower numbers are more preferred |
| **Routing Policy** | Controls the flow of routing information into or out of the routing table |
