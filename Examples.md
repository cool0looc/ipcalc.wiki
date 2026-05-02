# Examples

Real-world usage examples for ipcalc.

## Network Administration

### Example 1: Validate Server Configuration

Before deploying a server, validate the IP configuration:

```bash
# Validate single IP
ipcalc validate 192.168.1.100

# Validate entire subnet
ipcalc validate 192.168.1.0/24

# Check multiple configurations
ipcalc validate 10.0.0.50 172.16.0.100 192.168.1.200
```

### Example 2: Calculate Subnet Details

```bash
ipcalc subnet 192.168.1.0/24 --show-all
```

Output:
```
Network:      192.168.1.0/24
Netmask:      255.255.255.0
Wildcard:     0.0.0.255
Network:      192.168.1.0
Broadcast:    192.168.1.255
First IP:     192.168.1.1
Last IP:      192.168.1.254
Total IPs:    256
Usable Hosts: 254
```

---

## Subnet Planning

### Example 3: Plan New Department Subnet

New engineering department needs 100 hosts:

```bash
# Get planning recommendations
ipcalc plan 192.168.0.0/16 100

# Output shows optimal subnetting options
# Choose /25 for 126 hosts
ipcalc divide 192.168.0.0/24 2
```

### Example 4: VLSM for Multi-Department Network

```bash
# Enterprise with multiple departments
# Engineering: 500 hosts
# Sales: 200 hosts
# HR: 50 hosts
# IT: 25 hosts

ipcalc vlsm 10.0.0.0/8 500,200,50,25
```

Output:
```
Allocations:
  #1: 10.0.0.0/23   [510 hosts]  Engineering
  #2: 10.0.2.0/24   [254 hosts]  Sales
  #3: 10.0.3.0/26    [62 hosts]   HR
  #4: 10.0.3.64/27  [30 hosts]   IT
```

---

## IP Range Operations

### Example 5: Firewall Rule Conversion

Convert IP range from firewall to CIDR:

```bash
# Firewall has range notation
ipcalc expand 10.0.0.1-10.0.0.30
```

Output:
```
CIDR Blocks:
  10.0.0.0/27  (10.0.0.1 - 10.0.0.30)  [32 IPs, 30 usable]
```

### Example 6: Consolidate Multiple Subnets

```bash
# Consolidate adjacent networks
ipcalc summarize 192.168.0.0/24 192.168.1.0/24 192.168.2.0/24 192.168.3.0/24
```

Output:
```
Aggregated: 192.168.0.0/22
```

---

## DHCP Planning

### Example 7: Plan DHCP Scope

```bash
# Plan DHCP for office network
ipcalc dhcp 192.168.1.0/24 --reservations 10 --exclusions 3
```

Output includes:
- DHCP pool range
- Recommended static reservations
- Exclusion ranges
- isc-dhcp-server config template

### Example 8: Verify No Conflicts

```bash
# Check DHCP scope against existing networks
ipcalc conflict 192.168.1.0/24 192.168.2.0/24 192.168.10.0/24
```

---

## Security & Compliance

### Example 9: Audit Private IP Usage

```bash
# Check which IPs are private
ipcalc private 10.0.0.1 172.16.0.1 192.168.1.1 8.8.8.8 1.1.1.1
```

### Example 10: Lookup Special Networks

```bash
# Find TEST-NET ranges for documentation
ipcalc lookup DOCUMENTATION

# Check if IP is in CGNAT range
ipcalc lookup CGNAT
```

---

## Batch Processing

### Example 11: Process IP List from File

```bash
# Create input file
cat > ips.txt << EOF
192.168.1.0/24
10.0.0.0/8
172.16.0.0/12
192.0.2.0/24
EOF

# Process all at once
ipcalc subnet --file ips.txt
```

### Example 12: JSON Output for Automation

```bash
ipcalc subnet 192.168.1.0/24 --format json
```

```json
{
  "network": "192.168.1.0/24",
  "netmask": "255.255.255.0",
  "broadcast": "192.168.1.255",
  "first_host": "192.168.1.1",
  "last_host": "192.168.1.254",
  "total_ips": 256,
  "usable_hosts": 254
}
```

---

## Visualization

### Example 13: Visualize Network Hierarchy

```bash
ipcalc visualize 10.0.0.0/8 --depth 3
```

```
10.0.0.0/8
│
├── 10.0.0.0/16
│   ├── 10.0.0.0/20
│   └── 10.0.16.0/20
└── 10.1.0.0/16
    └── 10.1.0.0/20
```
