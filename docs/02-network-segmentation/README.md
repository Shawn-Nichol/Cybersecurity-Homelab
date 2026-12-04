# 02 – Network Segmentation with OPNsense

**Status:** Nearly complete. The firewall, four lab segments, per-segment rules, DHCP and three Debian test hosts are built, and tests T01–T09 have been run with firewall log evidence. Still pending: T01 from ATTACKER and MGMT (hosts exist, not yet run), T01 and T04 from the SIEM segment (no host there until Phase 04), and T10 (needs a second device on the home network). See [Verification](#verification).

## Overview

I am building a four-zone segmented lab (management, attacker, victim, SIEM) behind an OPNsense firewall. The lab segments sit on internal Proxmox bridges with no physical port and no IP on the hypervisor, so every path between zones passes through the firewall. Each segment has its own rule set with a logged block on private address space. I will prove the policy with logged traffic-flow tests. That gives the later phases (attack simulation, incident response, threat hunting, vulnerability management) clean, attributable network evidence.

This README documents what I have built and verified so far. Anything not yet built or tested is marked as pending.

## What This Demonstrates

**Segmentation design**
- Building isolated virtual networks on Proxmox (Linux bridges with no ports and no host IP)
- Deploying a virtual firewall with five NICs, and verifying NIC-to-bridge mapping by comparing MAC addresses in OPNsense against the Proxmox VM hardware
- Catching and correcting a default interface assignment that put the WAN and LAN on the wrong NICs

**Rule engineering**
- Designing ordered, per-interface rules: narrow allows to the gateway first, a logged block on private space (`RFC1918` alias), then a scoped internet allow
- Replacing default allow-all rules with scoped rules, and reviewing my own rule sets to catch errors before relying on them
- Extending the existing DHCP service (Dnsmasq) to more segments without running two DHCP servers

**Verification with log evidence**
- Testing policy from a host inside each segment, and counting a block as passed only when the terminal result and a logged block row in OPNsense Live View agree
- Demonstrating a one-directional rule (MGMT can reach VICTIM on SSH, VICTIM cannot reach MGMT) and a temporary allow rule tested blocked, allowed, blocked
- Filtering a noisy firewall log by label and source to isolate the entries for one test

**Change safety**
- Snapshotting before each risky change and keeping encrypted, offline configuration backups
- Restoring the administration anti-lockout rule and adding an explicit MGMT GUI rule before removing default allows
- Recovering from a self-inflicted GUI lockout through the VM console

**Hardening and supply chain**
- Reducing WAN exposure: GUI access limited to one host, and an unneeded public IPv6 address removed
- Verifying installers against published checksums, and stating what a checksum does not prove
- Cloning test VMs with unique hostnames, SSH host keys and machine IDs

## Architecture

| Zone | Bridge | Subnet | Firewall NIC | Gateway | DHCP | Status |
|---|---|---|---|---|---|---|
| WAN (home LAN) | `vmbr0` | home network (static address on the firewall) | `vtnet0` | home router | n/a | Configured |
| MGMT | `vmbr1` | 10.10.10.0/24 | `vtnet1` | 10.10.10.1 | .100–.199 | Configured, tested |
| ATTACKER | `vmbr2` | 10.10.20.0/24 | `vtnet2` | 10.10.20.1 | .100–.199 | Configured, tested |
| VICTIM | `vmbr3` | 10.10.30.0/24 | `vtnet3` | 10.10.30.1 | .100–.199 | Configured, tested |
| SIEM | `vmbr4` | 10.10.40.0/24 | `vtnet4` | 10.10.40.1 | none (static hosts) | Configured, rules built; no host until Phase 04 |

`vmbr1` to `vmbr4` have no bridge ports and no IP on the Proxmox host. The lab zones cannot reach the Proxmox UI except through rules I allow on the firewall.

![Lab network design as built: four segments behind OPNsense, test hosts, and key rules](images/00-diagram.svg)

*Lab design. MGMT, ATTACKER and VICTIM each have a Debian test host; the SIEM segment has no host until Phase 04.*

## Deployment

### Pre-flight

My node has a known fault where it resets under burst load with Intel Turbo Boost on (documented in Phase 01). Before the download and unpack, I turned turbo off and confirmed it.

Transcribed from my terminal:

```
root@pve:~# uname -r
7.0.14-24-pve
root@pve:~# echo 1 > /sys/devices/system/cpu/intel_pstate/no_turbo
root@pve:~# cat /sys/devices/system/cpu/intel_pstate/no_turbo
1
```

The setting returns to `0` after a node reboot, so I re-check it at the start of each session. I also created an encrypted archive of the Proxmox configuration (AES-256, passphrase in a password manager) and confirmed that the copy on my workstation matched the original by SHA-256 hash. I decrypted the archive to confirm it contained the VM definition after the VM was created. The backups are stored offline and are not in this repository.

### Bridges

I created `vmbr1` to `vmbr4` in the Proxmox GUI with no bridge ports and no IPv4 address, then applied the configuration. I left `vmbr0` alone.

Transcribed from my terminal (MAC addresses redacted):

```
root@pve:~# ip -br link show type bridge
vmbr0            UP             xx:xx:xx:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>
vmbr1            UNKNOWN        xx:xx:xx:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>
vmbr2            UNKNOWN        xx:xx:xx:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>
vmbr3            UNKNOWN        xx:xx:xx:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>
vmbr4            UNKNOWN        xx:xx:xx:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>
```

`UNKNOWN` on `vmbr1` to `vmbr4` is expected. The bridges have no ports, so there is no link state to report. After a node restart, all five bridges were still present. The MAC addresses on `vmbr1` to `vmbr4` had changed, which is consistent with bridges generating a new MAC at boot.

![Proxmox Network tab showing vmbr0 to vmbr4 (identifiers and home IP blurred)](images/01-bridges.png)

### Installer download and verification

I downloaded the OPNsense 26.7 amd64 DVD image from the LeaseWeb (Montreal) mirror to the node and compared its SHA-256 hash with the value published on the OPNsense download page before unpacking it. I compared once during the install, then repeated the check later on a fresh download of the same file to capture the evidence. The repeat download was deleted without unpacking.

Transcribed from my terminal and from the download page:

```
root@pve:~# sha256sum OPNsense-26.7-dvd-amd64.iso.bz2
95cafedda6d5b22ce832e249dc2309110fbee19f813ad78cf28bb3d387186bfb  OPNsense-26.7-dvd-amd64.iso.bz2
```

```
Download page: OPNsense-26.7-dvd-amd64.iso.bz2 (SHA256) :
95cafedda6d5b22ce832e249dc2309110fbee19f813ad78cf28bb3d387186bfb
```

The two values match. A checksum from the same site as the download does not prove the mirror was not tampered with, and the page itself says so. This check detects a corrupted or incomplete download, not a compromised source.

I unpacked the image with `bunzip2` with turbo off. The node did not reset, and the unpacked ISO was about 2 GB.

![sha256sum output on the node](images/03a-iso-checksum-node.png)
![Published SHA-256 on the OPNsense download page](images/03b-iso-checksum-website.png)

### OPNsense VM

| Setting | Value |
|---|---|
| Name / VMID | `opnsense-fw` / 100 |
| Machine / BIOS | q35 / SeaBIOS |
| CPU | 2 cores, type `host` |
| RAM | 4 GiB, ballooning off |
| Disk | 32 GB, VirtIO SCSI single, raw, discard on, on Btrfs-backed storage |
| NICs | 5 × VirtIO: `net0`=`vmbr0` through `net4`=`vmbr4`, Proxmox firewall off on each |
| Start at boot | Yes |

I used raw disk format to avoid copy-on-write layered on Btrfs. NIC order matters because `net0` to `net4` map to `vtnet0` to `vtnet4` inside OPNsense.

![OPNsense VM hardware (MAC addresses blurred)](images/02-vm-hardware.png)

I installed with the UFS option, then set the VM's CD/DVD drive to "Do not use any media" so it boots from disk.

## Configuration

### Interface assignment (WAN and MGMT)

After the install, OPNsense assigned **LAN to `vtnet0` and WAN to `vtnet1`**. That is the reverse of my design, where `vtnet0` is on `vmbr0` (my home network) and `vtnet1` is the management segment. Left alone, the firewall would have treated my home network as its LAN. I reassigned the interfaces from the console menu before configuring anything else.

Transcribed from the console menu after the fix (addresses on the WAN line redacted):

```
LAN (vtnet1)    -> v4: 10.10.10.1/24
WAN (vtnet0)    -> v4/DHCP4: <redacted>/24
                   v6/DHCP6: <redacted>
```

The WAN first received an address by DHCP from my home router. I then moved it to a static address outside the router's DHCP pool, set the upstream gateway to the router, and set the router as the DNS server. I disabled DHCPv6 in the console and later set IPv6 to None in the web interface (see Findings).

Hardware checksum offload, TCP segmentation offload, and large receive offload are disabled under Interfaces → Settings, which is standard for a virtualized firewall. I also ticked "Turn off IPv6" on the same page to disable IPv6 system-wide, since the lab does not use it.

![OPNsense Interfaces > Settings with the three offload options disabled and IPv6 turned off](images/04b-interfaces-settings.png)

![OPNsense Interfaces > Assignments (MAC addresses blurred)](images/04-interfaces-assigned.png)

Console menu after IPv6 was set to None. The WAN shows only an IPv4 line. WAN address and HTTPS fingerprint are redacted:

![OPNsense console menu with WAN address and certificate fingerprint redacted](images/05b-console-menu.png)

### WAN access and rules

My workstation is on the same network as the firewall's WAN. To reach the GUI from the WAN side I added one WAN rule (Findings 2 describes the lockout this caused the first time):

| Action | Protocol | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | TCP | single admin workstation (/32) | This Firewall | 443 | Admin workstation to firewall GUI |

![WAN rule list: single admin workstation to firewall GUI on 443](images/07-wan-rules.png)

### Segment interfaces (ATTACKER, VICTIM, SIEM)

I added `vtnet2`, `vtnet3` and `vtnet4` under Interfaces → Assignments, enabled each one, and set a description. I renamed the `lan` description to `MGMT`; its identifier stays `lan`, which is normal. Each interface uses IPv4 Static and IPv6 None:

| Description | Identifier | Device | Address |
|---|---|---|---|
| MGMT | `lan` | `vtnet1` | 10.10.10.1/24 |
| ATTACKER | `opt1` | `vtnet2` | 10.10.20.1/24 |
| VICTIM | `opt2` | `vtnet3` | 10.10.30.1/24 |
| SIEM | `opt3` | `vtnet4` | 10.10.40.1/24 |

**NIC mapping check.** Before enabling anything, I compared the MAC address of each `vtnet` device in OPNsense against the NIC list on VM 100's Hardware tab in Proxmox. All five matched, and each NIC sits on the intended bridge (`net0`–`net4` on `vmbr0`–`vmbr4`). I did this so a swapped pair could not mislabel the later tests.

![OPNsense Interfaces > Assignments with the Device column redacted](images/11-interfaces-assignments.png)
![Proxmox VM 100 hardware: each NIC on its intended bridge (MACs redacted)](images/11b-vm-nic-mapping.png)
![OPNsense Interfaces > Overview: four lab interfaces with static addresses (WAN row redacted)](images/12-interface-ip-config.png)

### Alias

I created an alias `RFC1918` (type Network(s)) containing `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, so the block rules read "block to RFC1918" instead of listing prefixes. The Loaded# column in the alias list was blank for this row, so I confirmed the alias under Firewall → Diagnostics → Aliases, where it listed the three ranges (observed; no screenshot).

![RFC1918 alias defined (type Network(s), three ranges)](images/13-alias-rfc1918.png)

### Anti-lockout rule

While preparing the MGMT clean-up I checked Firewall → Settings → Advanced and found **Disable administration anti-lockout rule** ticked, which I had set earlier in the build. I unticked it and saved. The automatically generated rules on MGMT then listed two "anti-lockout rule" entries (TCP to This Firewall, ports 80 and 443). That keeps GUI access on MGMT available even after the default allow rules are removed. I also added my own explicit MGMT rule for the GUI (below) so the access path does not depend on the generated rule alone.

![Anti-lockout rule enabled and listed under automatically generated rules (other generated rules redacted)](images/14b-anti-lockout-enabled.png)

### Firewall rules

Rules on OPNsense are evaluated per interface on traffic entering it, first match wins, and the default is deny. Every segment gateway address is itself RFC1918 space, so on each interface the narrow allows to the gateway sit **above** the block on RFC1918. If the block came first, ping and DNS to the firewall would also be blocked. On VICTIM and MGMT the broad "any" pass sits **below** the block, so it can never match private ranges. In the rule tables below, DNS is destination port 53 (OPNsense shows it as `domain`). "This Firewall" covers every address on the firewall, including the WAN address, so the ICMP and DNS allows also permit those two services to the WAN address from each segment. I accept that: they are the same services the firewall already offers on each gateway.

**VICTIM**

| # | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | ICMP | VICTIM net | This Firewall | – | off | VICTIM ICMP to gateway |
| 2 | Pass | TCP/UDP | VICTIM net | This Firewall | 53 | off | VICTIM DNS to gateway |
| 3 | Block | any | VICTIM net | `RFC1918` | – | **on** | VICTIM block RFC1918 |
| 4 | Pass | any | VICTIM net | any | – | off | VICTIM temp internet |

**ATTACKER and SIEM** (same three rules on each, source is that segment's net, no internet rule)

| # | Action | Protocol | Destination | Port | Log |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | This Firewall | 53 | off |
| 2 | Pass | ICMP | This Firewall | – | off |
| 3 | Block | any | `RFC1918` | – | **on** |

**MGMT** (replaces the two default "allow LAN to any" rules)

| # | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | ICMP | MGMT net | This Firewall | – | off | MGMT ICMP to gateway |
| 2 | Pass | TCP/UDP | MGMT net | This Firewall | 53 | off | MGMT DNS to gateway |
| 3 | Pass | TCP | MGMT net | This Firewall | 443 | off | MGMT to firewall GUI |
| 4 | Pass | TCP | MGMT net | VICTIM net | 22 | off | MGMT SSH to VICTIM |
| 5 | Block | any | MGMT net | `RFC1918` | – | **on** | MGMT block RFC1918 |
| 6 | Pass | any | MGMT net | any | – | off | MGMT temp internet |

I built the new MGMT rules first, applied them, then deleted the IPv4 and IPv6 default allow rules and applied again. I confirmed I could still reach the GUI through the WAN address afterwards.

![VICTIM rules](images/15-rules-victim.png)
![ATTACKER rules](images/16-rules-attacker.png)
![SIEM rules](images/17-rules-siem.png)
![MGMT rules after removing the default allow rules](images/18-rules-mgmt.png)

### DHCP

MGMT already received addresses from **Dnsmasq DNS & DHCP** (range 10.10.10.100–.199, Dnsmasq DNS on port 53053 so it does not clash with Unbound on 53). Kea DHCP is installed but disabled with no subnets. I did not enable Kea, to avoid two DHCP servers on one segment. I added ATTACKER and VICTIM to the Dnsmasq interface list and created a range on each:

| Interface | Start | End |
|---|---|---|
| MGMT | 10.10.10.100 | 10.10.10.199 |
| ATTACKER | 10.10.20.100 | 10.10.20.199 |
| VICTIM | 10.10.30.100 | 10.10.30.199 |

OPNsense generated the "allow access to DHCP server" rules for ATTACKER and VICTIM automatically once the ranges existed, so I added no manual DHCP rules. SIEM has no range; hosts there will use static addresses so Wazuh agents have a stable manager IP. Each test host received a lease inside its range (see Test hosts below).

![Dnsmasq DHCP ranges for MGMT, ATTACKER and VICTIM](images/19-dhcp-ranges.png)

### Test hosts

For the traffic tests I used small Debian VMs, one per segment, so a blocked connection can only be the firewall rule and not an application or AD issue. Windows hosts and Active Directory come in Phase 03.

**Installer.** I downloaded the Debian 13.8.0 amd64 netinst ISO to the node with a hash set on the download, taken from Debian's `SHA512SUMS` file. Proxmox reported `checksum verified` and the task ended `TASK OK`. As with OPNsense, this detects a corrupted download, not a compromised mirror. Turbo Boost was off (`no_turbo` = 1) when I checked at the start of the session.

![Proxmox download task log: Debian netinst checksum verified](images/20-debian-iso-verified.png)

**VICTIM host.** I built `victim-deb01` (VM 101) with 1 core (type `host`), 1 GiB RAM with ballooning off, an 8 GiB raw disk on Btrfs-backed storage with discard on, and one VirtIO NIC on `vmbr3` with the Proxmox firewall off. I did a minimal install with the SSH server and no desktop. The installer obtained a DHCP lease and reached the Debian mirror through the VICTIM rules, which was the first working end-to-end check of DHCP, DNS and the temporary internet rule. `curl` was not installed by default, so I added it with `apt`.

**ATTACKER and MGMT hosts.** I cloned `victim-deb01` from its `fresh-install` snapshot (full clone, raw, Btrfs-backed storage) to make `attacker-deb01` (VM 102, `vmbr2`) and `mgmt-deb01` (VM 103, `vmbr1`). Proxmox gave each clone a new MAC address. On each clone I changed the hostname and `/etc/hosts`, removed and regenerated the SSH host keys (`ssh-keygen -A`), and created a new machine ID, so the clones do not look identical.

| Host | VM | Bridge | Segment | Lease observed |
|---|---|---|---|---|
| `mgmt-deb01` | 103 | `vmbr1` | MGMT | 10.10.10.164 |
| `attacker-deb01` | 102 | `vmbr2` | ATTACKER | 10.10.20.139 |
| `victim-deb01` | 101 | `vmbr3` | VICTIM | 10.10.30.170 |

Each host's default route pointed at its segment gateway (`.1`), set by DHCP. I took a `fresh-install` snapshot of each VM (RAM not included).

![victim-deb01 hardware: NIC on vmbr3 (MAC redacted)](images/21-victim-vm-hardware.png)
![victim-deb01 lease inside the VICTIM range](images/22-victim-dhcp-lease.png)
![attacker-deb01 hardware: NIC on vmbr2 (MAC redacted)](images/25-attacker-vm-hardware.png)
![attacker-deb01 lease inside the ATTACKER range](images/26-attacker-dhcp-lease.png)
![mgmt-deb01 hardware: NIC on vmbr1 (MAC redacted)](images/34-mgmt-vm-hardware.png)
![mgmt-deb01 lease inside the MGMT range](images/35-mgmt-dhcp-lease.png)

### Compensating controls and accepted risks

| Item | Type | Notes |
|---|---|---|
| WAN "Block private networks" unticked | **Accepted risk** | The WAN is my private home LAN behind NAT, so this block would break access. |
| WAN GUI rule limited to one /32 | **Compensating control** | Only my admin workstation can reach the GUI from the WAN side. To be removed once a jump host exists. |
| IPv6 set to None on the WAN, and "Turn off IPv6" enabled system-wide | **Compensating control** | The lab is IPv4-only. This removed a publicly routable address from the WAN. |
| Logged block on RFC1918 on every segment | **Control** | Stops lateral movement and access to the home router and Proxmox; supplies the log evidence for the tests. |
| Anti-lockout rule enabled, plus explicit MGMT GUI rule | **Compensating control** | Keeps MGMT admin access if other MGMT rules change. |
| "Temp internet" pass on VICTIM and MGMT | **Temporary, accepted risk** | Allows updates while building. To be narrowed or removed before the attack-simulation phase. |
| Default "allow LAN to any" rules on MGMT | Removed | Replaced by the six scoped MGMT rules. |
| No port forwards, no UPnP | Control | None configured. |
| ATTACKER to VICTIM SSH test rule | **Temporary test rule** | Added for T05b, logged, then disabled after the test. It is still in the config, disabled, and will be deleted when the phase is closed. |
| Test VMs on isolated segments with lab-only credentials | **Accepted risk** | The hosts hold nothing of value and sit behind the rules above. |

### Snapshots and backups

I take a Proxmox snapshot of VM 100 (RAM not included) before each risky change. Current list: `base-config`, `interfaces-added`, `segment-rules`, `mgmt-rules`, `dhcp-added`. I retook `mgmt-rules` after fixing a rule-removal error (see Findings), so it reflects the clean MGMT rule set. Each test VM (101, 102, 103) has its own `fresh-install` snapshot. I also made encrypted backups of the Proxmox configuration, kept offline. I did not commit any backup or the OPNsense `config.xml`, because they contain credential hashes and keys.

![Proxmox snapshot list for VM 100](images/10-snapshot-list.png)

## Testing and Evidence

I ran each test from the Debian host on the segment under test, then confirmed the result in Firewall → Log Files → Live View. A timeout alone cannot tell a firewall block from a host that does not answer, so I counted a blocked test as passed only when the terminal result and a logged block row agreed. Live View timestamps are in UTC.

Commands, transcribed from my terminal (home-network addresses replaced):

```
# victim-deb01
ping -c 2 -W 2 10.10.30.1 | tail -n 2; getent ahostsv4 debian.org | head -n1   # T01
curl -4 -sS -I -m 10 https://debian.org | head -n 1                            # T02
ping -c 2 -W 2 <home router> | tail -n 2                                       # T03
curl -4 -sS -k -m 5 -o /dev/null https://<Proxmox host>:8006                   # T04
timeout 5 bash -c '</dev/tcp/10.10.40.10/1514'; echo "exit: $?"                # T09

# attacker-deb01
curl -4 -sS -k -m 5 -o /dev/null https://<Proxmox host>:8006; echo "exit: $?"   # T04
timeout 5 bash -c '</dev/tcp/10.10.30.170/22'; echo "exit: $?"                 # T05a, T05b
timeout 5 bash -c '</dev/tcp/10.10.40.10/443'; echo "exit: $?"                 # T06
timeout 5 bash -c '</dev/tcp/10.10.20.1/443'; echo "exit: $?"                  # T07

# mgmt-deb01 and victim-deb01
timeout 5 bash -c '</dev/tcp/10.10.30.170/22'; echo "exit: $?"                 # T08a (from MGMT)
timeout 5 bash -c '</dev/tcp/10.10.10.164/22'; echo "exit: $?"                 # T08b (from VICTIM)
```

The `/dev/tcp` form tests a TCP port with bash alone. Exit `0` means connected, `1` means refused, and `124` means the attempt timed out.

| ID | Terminal result | Live View |
|---|---|---|
| T01 | 2 of 2 replies from `10.10.30.1`; `debian.org` resolved to an IPv4 address | Pass rules for the gateway are not logged, so no row |
| T02 | `HTTP/2 302` | Temporary internet rule is not logged, so no row |
| T03 | 100% packet loss to the home router | 5 ICMP rows, VICTIM In, block, label `VICTIM block RFC1918` |
| T04 (VICTIM) | `curl: (28) Connection timed out after 5002 milliseconds` | 5 TCP rows to the Proxmox host :8006, same label |
| T04 (ATTACKER) | curl exit 28 | 5 TCP rows to :8006, label `ATTACKER block RFC1918` |
| T05a | exit 124 | 5 TCP rows to `10.10.30.170:22`, label `ATTACKER block RFC1918` |
| T05b (rule enabled) | exit 0 | 1 pass row, label `ATTACKER to VICTIM SSH`, plus a matching `VICTIM Out` pass row |
| T05c (rule disabled again) | exit 124 | 5 block rows to `10.10.30.170:22` |
| T06 | exit 124 | 5 TCP rows to `10.10.40.10:443`, label `ATTACKER block RFC1918` |
| T07 | exit 124 | 5 TCP rows to `10.10.20.1:443`, same label |
| T08a | exit 0 | pass row on MGMT to `10.10.30.170:22`, label `MGMT SSH to VICTIM` |
| T08b | exit 124 | 5 TCP rows on VICTIM to `10.10.10.164:22`, label `VICTIM block RFC1918` |
| T09 | exit 124 | 5 TCP rows to `10.10.40.10:1514`, label `VICTIM block RFC1918` |

**Reading the rows.** A blocked TCP attempt produced 5 log rows with the same source port. I read that as one connection attempt retransmitting its first packet about once a second until my 5-second timeout, not five separate connections. A passed connection produced one row, because only the first packet of a connection is logged.

**What the tests do and do not show.** No host exists on the SIEM segment yet, so T06 and T09 show that the firewall dropped the traffic, not that a service refused it; the log rows are the evidence. T05a–c show the same connection blocked, allowed and blocked again as I enabled and disabled one logged rule. T08 shows a one-directional policy: MGMT can reach VICTIM on SSH and VICTIM cannot reach MGMT. T04 was not run from the SIEM segment.

**Unplanned observation.** `attacker-deb01` tried to reach many different public NTP servers (UDP 123) about every 10 seconds. Each attempt was blocked with the label `Default deny / state violation rule`, not my block rule, because the destination is not private space and ATTACKER has no internet rule. That is consistent with ATTACKER having no path to the internet, although it was not a planned test.

![victim-deb01 terminal: T01 to T04](images/23-victim-t01-t04.png)
![Live View: VICTIM blocks to the home router and Proxmox host, home-network addresses redacted](images/24-victim-t03-t04-liveview.png)
![attacker-deb01 terminal: T04 to T07](images/28-attacker-t04-t07.png)
![Live View: ATTACKER blocks filtered by label contains RFC1918](images/27-attacker-blocks-liveview.png)
![Live View: T05 blocked, allowed, blocked](images/29-attacker-t05-liveview.png)
![Live View: T05b pass row with the test rule enabled](images/29b-attacker-t05b-liveview.png)
![attacker-deb01 terminal: T05b enabled then disabled](images/30-attacker-t05b-terminal.png)
![ATTACKER rules after T05: test rule disabled](images/31-attacker-rules-after-t05.png)
![Live View: VICTIM block to SIEM :1514 (T09)](images/32-victim-t09-liveview.png)
![victim-deb01 terminal: T09](images/33-victim-t09-terminal.png)
![mgmt-deb01 terminal: T08a](images/36-t08a-mgmt-terminal.png)
![victim-deb01 terminal: T08b](images/37-t08b-victim-terminal.png)
![Live View: T08a pass and T08b blocks](images/38-t08-liveview.png)

## Findings

1. **Default interface assignment was reversed.** OPNsense put LAN on `vtnet0` and WAN on `vtnet1`. I caught it from the console menu before configuring anything and reassigned the interfaces.
2. **Self-inflicted GUI lockout.** To reach the GUI from the WAN side, I disabled the packet filter from the console (`pfctl -d`), then saved a WAN setting and applied it before adding the admin allow rule. I lost GUI access. **Hypothesis (not tested):** applying the change reloaded the ruleset and turned the packet filter back on, so the default deny blocked me before my allow rule existed. I recovered through the Proxmox VM console by disabling the packet filter again, adding the rule, and applying once. Lesson: add the allow rule before applying.
3. **WAN picked up a public IPv6 address.** Even after I cleared DHCPv6 in the console, the console still showed an IPv6 address. **Hypothesis (not tested):** it came from router advertisements (SLAAC) rather than DHCPv6. After I set IPv6 to None in the web interface, the console menu no longer showed an IPv6 line. I then also enabled the system-wide "Turn off IPv6" setting.
4. **GUI appeared unreachable after the static IP change.** My browser defaulted to `http://`. The GUI listens on HTTPS, and the page loaded once I typed `https://`.
5. **Settings persisted across a firewall reboot.** After a reboot, the GUI was reachable at the static address with the admin rule intact.
6. **Brief link drop on the node (untested cause).** The Proxmox journal showed the physical NIC link go down and come back about 8 seconds later, with no reboot. I did not investigate further. Possible causes are the cable, the router port, or the NIC.
7. **Anti-lockout rule was disabled.** The "Disable administration anti-lockout rule" option was ticked, which I had set earlier in the build. I only noticed it while planning the MGMT clean-up. After unticking and saving, the generated rules showed the anti-lockout entries for ports 80 and 443. Had I removed the MGMT default allows first, MGMT would have had no GUI path of its own.
8. **IPv4 default allow rule survived my first clean-up.** After building the new MGMT rules and deleting defaults, review of the rule list showed the IPv6 default gone but the IPv4 "Default allow LAN to any" rule still present. With it in place, my block rule below it could never match. I do not know why the first delete missed it. I deleted it, applied, confirmed the list showed six rules, and retook the `mgmt-rules` snapshot.
9. **Rule review caught two small errors.** One VICTIM rule description had a typo, and the MGMT SSH rule had its source set to `any` instead of `MGMT net`. I corrected both and re-applied. Lesson: review each rule list against the plan before relying on it.
10. **Alias showed blank "Loaded" cells.** The grid showed no loaded count for `RFC1918`, so I did not rely on it. Firewall → Diagnostics → Aliases listed the three ranges. The tests in [Testing and Evidence](#testing-and-evidence) then confirmed the alias in use: T03 (home router, 192.168.0.0/16) and T04–T09 (10.0.0.0/8) all hit a `block RFC1918` rule. The 172.16.0.0/12 range has not been exercised.
11. **DHCP was already running on Dnsmasq, not Kea.** Kea was present but disabled. I extended Dnsmasq rather than enabling a second DHCP server.
12. **Could not log in after the Debian install.** Neither the root nor the user password worked at the console. I did not determine why; the likely causes are a typing error or a key being mapped differently by the browser console, but I did not test either. I reset both passwords by editing the boot entry in GRUB to start a shell (`init=/bin/bash`), remounting the disk read-write and running `passwd`. The new passwords then worked, which suggests the console keyboard mapping was fine.
13. **Passing rules leave no log row unless logging is on.** My first T05b allow rule had logging off, so a passing test would have produced no evidence. I ticked Log on that rule before testing and confirmed the pass row in Live View. The block rules already had logging on.
14. **A noisy log hid the test rows.** The WAN logged blocked broadcast traffic from another device on my home network, and the ATTACKER host's NTP attempts filled the 25-row table within minutes. I filtered by interface, source address and `label contains RFC1918` to isolate each test. The older rows were still in the log.

## Verification

Evidence links open the screenshot in `images/`.

| ID | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| V01 | Bridges `vmbr1`–`vmbr4` exist with no ports | Present | Pass | [`01`](images/01-bridges.png) |
| V02 | Installer SHA-256 matches published value | Match | Pass | [`03a`](images/03a-iso-checksum-node.png), [`03b`](images/03b-iso-checksum-website.png) |
| V03 | WAN and LAN on the intended NICs | `vtnet0` / `vtnet1` | Pass (after fix) | [`04`](images/04-interfaces-assigned.png) |
| V04 | GUI reachable after firewall reboot | Reachable | Pass | Observed; no screenshot |
| V05 | Each `vtnet` MAC matches its Proxmox NIC and bridge | `vtnet0`–`4` on `vmbr0`–`4` | Pass | [`11`](images/11-interfaces-assignments.png), [`11b`](images/11b-vm-nic-mapping.png) |
| V06 | Segment interfaces have intended static addresses | 10.10.10/20/30/40.1/24 | Pass | [`12`](images/12-interface-ip-config.png) |
| V07 | `RFC1918` alias loaded with three ranges | Listed in Diagnostics | Pass | [`13`](images/13-alias-rfc1918.png); Diagnostics view observed |
| V08 | Anti-lockout rule present on MGMT | Ports 80 and 443 listed | Pass | [`14b`](images/14b-anti-lockout-enabled.png) |
| V09 | MGMT default allows removed, GUI still reachable via WAN | Six rules; GUI loads | Pass | [`18`](images/18-rules-mgmt.png); GUI access observed |
| V10 | DHCP leases on MGMT, ATTACKER, VICTIM | Address inside each range | Pass (.164, .139, .170) | [`19`](images/19-dhcp-ranges.png), [`22`](images/22-victim-dhcp-lease.png), [`26`](images/26-attacker-dhcp-lease.png), [`35`](images/35-mgmt-dhcp-lease.png) |
| T01 | Any segment → gateway ping and DNS | Pass | Pass from VICTIM. **Pending** from ATTACKER and MGMT; SIEM has no host | [`23`](images/23-victim-t01-t04.png) |
| T02 | VICTIM → internet HTTPS | Pass | Pass (`HTTP/2 302`) | [`23`](images/23-victim-t01-t04.png) |
| T03 | VICTIM → home router | Blocked, logged | Pass | [`23`](images/23-victim-t01-t04.png), [`24`](images/24-victim-t03-t04-liveview.png) |
| T04 | VICTIM / ATTACKER / SIEM → Proxmox :8006 | Blocked, logged | Pass from VICTIM and ATTACKER. Not run from SIEM (no host) | [`24`](images/24-victim-t03-t04-liveview.png), [`27`](images/27-attacker-blocks-liveview.png), [`28`](images/28-attacker-t04-t07.png) |
| T05a–c | ATTACKER → VICTIM :22: no rule, rule enabled, rule disabled | Blocked, pass, blocked | Pass | [`27`](images/27-attacker-blocks-liveview.png), [`29`](images/29-attacker-t05-liveview.png), [`29b`](images/29b-attacker-t05b-liveview.png), [`30`](images/30-attacker-t05b-terminal.png), [`31`](images/31-attacker-rules-after-t05.png) |
| T06 | ATTACKER → SIEM :443 | Blocked, logged | Pass (no SIEM host; block shown in the log) | [`27`](images/27-attacker-blocks-liveview.png), [`28`](images/28-attacker-t04-t07.png) |
| T07 | ATTACKER → firewall GUI :443 | Blocked, logged | Pass | [`27`](images/27-attacker-blocks-liveview.png), [`28`](images/28-attacker-t04-t07.png) |
| T08a/b | MGMT → VICTIM :22; VICTIM → MGMT :22 | Pass; blocked, logged | Pass | [`36`](images/36-t08a-mgmt-terminal.png), [`37`](images/37-t08b-victim-terminal.png), [`38`](images/38-t08-liveview.png) |
| T09 | VICTIM → SIEM :1514 (placeholder for Phase 04) | Blocked, logged | Pass (no SIEM host; block shown in the log) | [`32`](images/32-victim-t09-liveview.png), [`33`](images/33-victim-t09-terminal.png) |
| T10 | Non-admin host → firewall WAN :443 | Blocked | **Pending** (only one host on the home network) | |
| O01 | ATTACKER → public NTP (observed, not planned) | Default deny | Observed blocked, label `Default deny / state violation rule` | [`29`](images/29-attacker-t05-liveview.png) |

## Next Steps

Open items before this phase is closed, or carried into later phases:

- Run T01 from `attacker-deb01` and `mgmt-deb01`.
- Run T01 and T04 from the SIEM segment once the Wazuh host exists (Phase 04).
- Run T10 once a second device is on the home network.
- Verify the OPNsense and Debian installer **signatures** (OPNsense `.sig` with its published public key; Debian `SHA512SUMS.sign` with `gpg`), so the check covers a compromised mirror and not only a corrupted download.
- Delete the disabled ATTACKER to VICTIM SSH test rule.
- Narrow or remove the "temp internet" rules on VICTIM and MGMT before the attack-simulation phase.
- Replace the WAN GUI rule with access through a jump host on MGMT.
