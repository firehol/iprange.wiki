# iprange

`iprange` is a fast command-line tool for managing IPv4 and IPv6 address sets. It reads IPs, CIDRs, ranges, and hostnames, normalizes them into optimal non-overlapping sets, and performs set operations: union, intersection, difference, complement, comparison, and prefix reduction.

**Repository**: [github.com/firehol/iprange](https://github.com/firehol/iprange)

The full reference documentation is in the [README](https://github.com/firehol/iprange#readme).

## Quick reference

```
iprange [options] file1 file2 ...
```

### Address family

| Flag | Mode |
|------|------|
| *(default)* | IPv4 |
| `-4` / `--ipv4` | Explicit IPv4 |
| `-6` / `--ipv6` | IPv6 (accepts both IPv6 and IPv4, normalizes IPv4 to `::ffff:x.x.x.x`) |

### Operations

| Option | Operation | Output |
|--------|-----------|--------|
| *(default)* | Union / merge | CIDR |
| `--common` | Intersection | CIDR |
| `--except` | A minus B (positional) | CIDR |
| `--diff` | Symmetric difference (positional) | CIDR |
| `--ipset-reduce N` | Merge + reduce prefixes | CIDR |
| `--compare` | All vs all | CSV |
| `--compare-first` | First vs rest | CSV |
| `--compare-next` | Group vs group (positional) | CSV |
| `--count-unique` / `-C` | Merged counts | CSV |
| `--count-unique-all` | Per-file counts | CSV |

### Output format

| Option | Format |
|--------|--------|
| *(default)* | CIDR (`10.0.0.0/24`) |
| `-j` / `--print-ranges` | Ranges (`10.0.0.0-10.0.0.255`) |
| `-1` / `--print-single-ips` | One IP per line |
| `--print-binary` | Binary (same-architecture cache) |

### Input formats

One entry per line. All formats can be mixed:

**IPv4**: `1.2.3.4`, `1.2.3.0/24`, `1.2.3.0/255.255.255.0`, `1.2.3.0 - 1.2.3.255`, `10.1` (abbreviated), numeric integers, hostnames.

**IPv6** (with `-6`): `2001:db8::1`, `2001:db8::/32`, `::ffff:10.0.0.1`, `::1`, plain IPv4 (auto-mapped), hostnames (AAAA+A).

**Special**: `@filelist.txt` (one filename per line), `@directory/` (all files in dir), `-` (stdin), `file as name` (rename in CSV).

**Comments**: `#` or `;` start comments (inline or full-line).

---

## Optimizing ipsets for iptables

This is the most distinctive feature of `iprange`, so it deserves a detailed explanation.

### The problem

netfilter/iptables `hash:net` ipsets (netsets) are very fast. The number of entries in an ipset does not affect lookup performance. However, each **distinct prefix length** in the netset adds one extra lookup. A netset using all 32 possible IPv4 prefixes forces 32 lookups per packet.

### The solution

`iprange --ipset-reduce` consolidates prefixes while keeping the matched IP set identical. For example, one /23 entry becomes two /24 entries — same IPs, one fewer prefix.

### Example: Greece country IPs

The GeoLite2 netset for Greece:

```bash
$ iprange -C --header country_gr.netset
entries,unique_ips
406,6304132
```

406 entries, 6.3 million unique IPs. The prefix breakdown (`-v`):

```
prefix /13 counts 1 entries
prefix /14 counts 3 entries
prefix /15 counts 7 entries
prefix /16 counts 42 entries
prefix /17 counts 19 entries
prefix /18 counts 17 entries
prefix /19 counts 21 entries
prefix /20 counts 21 entries
prefix /21 counts 30 entries
prefix /22 counts 50 entries
prefix /23 counts 50 entries
prefix /24 counts 98 entries
prefix /25 counts 4 entries
prefix /27 counts 2 entries
prefix /28 counts 7 entries
prefix /29 counts 25 entries
prefix /31 counts 3 entries
prefix /32 counts 6 entries
```

**18 distinct prefixes** = 18 lookups per packet.

After reduction:

```bash
$ iprange -v --ipset-reduce 20 country_gr.netset >/dev/null
Eliminated 15 out of 18 prefixes (3 remain in the final set).

prefix /21 counts 3028 entries
prefix /24 counts 398 entries
prefix /32 counts 900 entries
```

**3 prefixes, 4326 entries** — same 6.3 million unique IPs. The kernel now does 3 lookups instead of 18.

### How it works

The algorithm is optimal: it finds the prefix whose elimination adds the fewest entries, merges it into the next available prefix, and repeats until the entry limit is reached.

**Parameters:**

| Option | Default | Purpose |
|--------|---------|---------|
| `--ipset-reduce PERCENT` | 20 | Allow this % increase in entries |
| `--ipset-reduce-entries ENTRIES` | 16384 | Minimum absolute entry cap |

The maximum acceptable entries = `max(current_entries * (1 + PERCENT/100), ENTRIES)`.

This design works well across all netset sizes:
- Small netsets (hundreds of entries): scaled up to ENTRIES
- Large netsets (hundreds of thousands): scaled by PERCENT

### Example with both parameters

```bash
$ iprange -v --ipset-reduce 20 --ipset-reduce-entries 50000 country_gr.netset >/dev/null
Eliminated 16 out of 18 prefixes (2 remain in the final set).

prefix /24 counts 24622 entries
prefix /32 counts 900 entries
```

With the higher entry cap, one more prefix was eliminated: 2 prefixes, 25,522 entries.

### Lossless round-trip

The reduction is lossless. Piping reduced output back through `iprange` reproduces the original optimized set:

```bash
iprange --ipset-reduce 100 blocklist.txt | iprange -v >/dev/null
# output is identical to: iprange -v blocklist.txt >/dev/null
```

### Large netset example

A large blocklist (218,307 entries, 25 prefixes, 765 million IPs):

```bash
$ iprange -v --ipset-reduce 20 --ipset-reduce-entries 50000 ib_bluetack_level1.netset >/dev/null
Eliminated 17 out of 25 prefixes (8 remain in the final set).

prefix /16 counts 11118 entries
prefix /20 counts 5216 entries
prefix /24 counts 46718 entries
prefix /26 counts 17902 entries
prefix /27 counts 18123 entries
prefix /28 counts 32637 entries
prefix /29 counts 94802 entries
prefix /32 counts 33570 entries
```

From 25 prefixes to 8, by increasing entries from 218,307 to 260,086. At 50% increase: 6 prefixes. At 100%: 5 prefixes.

---

## Related projects

- [FireHOL IP Lists](https://iplists.firehol.org) — curated collection of IP blocklists, updated daily using `iprange`
- [FireHOL](https://github.com/firehol/firehol) — Linux firewall tool that uses `iprange` for ipset management
- [update-ipsets](https://github.com/firehol/firehol/blob/master/sbin/update-ipsets) — script that downloads, processes, and maintains IP blocklists using `iprange`
