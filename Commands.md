# Command Reference

Complete reference for all ipcalc commands.

## Core Commands

### validate
Validate IP addresses or CIDR notation.

```bash
ipcalc validate 192.168.1.1
ipcalc validate 192.168.1.0/24
ipcalc validate --strict 10.0.0.0/8
```

**Options:**
- `IP_OR_CIDR...` - One or more IPs/CIDRs to validate

---

### subnet
Calculate detailed subnet information.

```bash
ipcalc subnet 192.168.1.0/24
ipcalc subnet --show-all 10.0.0.0/8
```

**Options:**
- `--show-all, -s` - Show complete details

---

### range
Show IP range for CIDR notation.

```bash
ipcalc range 192.168.1.0/24
```

---

## Conversion Commands

### expand
Convert IP range to CIDR notation.

```bash
ipcalc expand 192.168.1.1-192.168.1.254
ipcalc expand 10.0.0.1-10.0.0.30 --min-prefix 27 --max-prefix 30
```

**Options:**
- `--min-prefix, -n` - Minimum prefix length (default: 8)
- `--max-prefix, -m` - Maximum prefix length (default: 32)

---

### convert
Convert between IP formats.

```bash
ipcalc convert 192.168.1.1
ipcalc convert 192.168.1.1 --to-format binary
ipcalc convert 3232235777 --to-format dotted
```

**Formats:** `dotted`, `integer`, `binary`, `hex`

---

### summarize
Aggregate multiple CIDRs into supernets.

```bash
ipcalc summarize 192.168.1.0/24 192.168.2.0/24
```

---

## Network Planning Commands

### divide
Divide network into equal subnets.

```bash
ipcalc divide 192.168.1.0/24 4
```

---

### vlsm
Variable Length Subnet Masking calculator.

```bash
ipcalc vlsm 10.0.0.0/8 10000,5000,2000,1000
```

---

### plan
Intelligent subnet planning recommendations.

```bash
ipcalc plan 192.168.1.0/24
ipcalc plan 192.168.1.0/24 100 50 25
```

---

## Classification Commands

### classify
Classify IP into A/B/C/D/E class.

```bash
ipcalc classify 10.0.0.1
ipcalc classify 172.16.0.1 192.168.1.1
```

---

### private
Check if IP is private/public.

```bash
ipcalc private 10.0.0.1
ipcalc private 8.8.8.8
```

---

### lookup
Lookup well-known network ranges.

```bash
ipcalc lookup --list
ipcalc lookup RFC1918
```

**Available networks:** RFC1918, LOOPBACK, LINKLOCAL, MULTICAST, DOCUMENTATION, CGNAT

---

## Advanced Commands

### visualize
ASCII tree visualization.

```bash
ipcalc visualize 192.168.1.0/24
ipcalc visualize 10.0.0.0/8 --depth 3
```

---

### conflict
Detect IP conflicts.

```bash
ipcalc conflict 192.168.1.0/24 192.168.1.128/25
```

---

### dhcp
DHCP scope planning.

```bash
ipcalc dhcp 192.168.1.0/24
ipcalc dhcp 192.168.1.0/24 --reservations 10 --exclusions 5
```

---

## Global Options

| Option | Description |
|--------|-------------|
| `-f, --format` | Output format: `human`, `json`, `yaml`, `csv` |
| `--strict` | Fail on any invalid input |
| `-i, --file` | Input file for batch processing |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show help |
| `-V, --version` | Show version |
