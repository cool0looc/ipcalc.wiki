# Quick Start Guide

Get up and running with ipcalc in 5 minutes!

## Basic Concepts

### CIDR Notation
CIDR (Classless Inter-Domain Routing) notation combines an IP address with a prefix length:
- `192.168.1.0/24` means 24 bits for the network, 8 bits for hosts
- `/24` = 256 IPs (254 usable)
- `/25` = 128 IPs (126 usable)
- `/26` = 64 IPs (62 usable)

### IP Range Format
IP ranges are specified as `START-END`:
- `192.168.1.1-192.168.1.254`
- `10.0.0.1-10.0.0.30`

## Your First Calculations

### 1. Calculate Subnet Information

```bash
ipcalc subnet 192.168.1.0/24
```

Output:
```
Network:      192.168.1.0/24
Netmask:      255.255.255.0
Broadcast:    192.168.1.255
First Host:   192.168.1.1
Last Host:    192.168.1.254
Usable Hosts: 254
```

### 2. Convert IP Range to CIDR

```bash
ipcalc expand 192.168.1.1-192.168.1.254
```

Output:
```
IP Range:   192.168.1.1-192.168.1.254
CIDR Blocks:
  192.168.1.0/24
```

### 3. Check Private IP

```bash
ipcalc private 10.0.0.1
```

Output:
```
Address:    10.0.0.1
Type:       Private IP address
Reference:  RFC1918
Status:     Private
```

### 4. Divide Network into Subnets

```bash
ipcalc divide 192.168.1.0/24 4
```

Output:
```
Subnets:
  #1: 192.168.1.0/26   [64 IPs, 62 usable]
  #2: 192.168.1.64/26  [64 IPs, 62 usable]
  #3: 192.168.1.128/26 [64 IPs, 62 usable]
  #4: 192.168.1.192/26 [64 IPs, 62 usable]
```

### 5. Aggregate Multiple CIDRs

```bash
ipcalc summarize 192.168.1.0/24 192.168.2.0/24
```

Output:
```
Aggregated: 192.168.1.0/23
```

## Common Workflows

### Network Planning Workflow

```bash
# 1. Check available space
ipcalc subnet 10.0.0.0/8

# 2. Plan VLSM allocation
ipcalc vlsm 10.0.0.0/8 10000,5000,2000,1000

# 3. Visualize structure
ipcalc visualize 10.0.0.0/8 --depth 2
```

### DHCP Planning Workflow

```bash
# Plan DHCP scope
ipcalc dhcp 192.168.1.0/24 --reservations 10 --exclusions 5

# Check for conflicts with existing networks
ipcalc conflict 192.168.1.0/24 192.168.2.0/24 192.168.3.0/24
```

## Next Steps

- Read [Command Reference](Commands) for all available commands
- Check [Examples](Examples) for real-world scenarios
- See [FAQ](FAQ) for common questions
