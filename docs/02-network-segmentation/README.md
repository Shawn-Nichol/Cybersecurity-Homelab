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

## Policy at a Glance

Every lab interface allows ICMP and DNS to its own gateway, then blocks and logs traffic to private address space (`RFC1918` alias), then falls to default deny. First match wins.

| Segment | Internet | Allowed to other zones | Notes |
|---|---|---|---|
| MGMT | Temporary | Firewall GUI :443; SSH to VICTIM :22 | Anti-lockout rule plus an explicit GUI rule |
| ATTACKER | None | None | ATTACKER to VICTIM SSH test rule is disabled |
| VICTIM | Temporary | None | Cannot reach MGMT (one-way SSH, T08) |
| SIEM | None | None | No host until Phase 04 |
| WAN | n/a | One admin workstation (/32) to GUI :443 | No port forwards, IPv6 off |

Full rule tables, rule order and accepted risks: [firewall-rules.md](firewall-rules.md).

## Documentation

| Page | What it covers |
|---|---|
| [build.md](build.md) | Pre-flight, bridges, installer verification, the OPNsense VM, interface assignment and NIC mapping, WAN access, DHCP, test hosts, snapshots and backups |
| [firewall-rules.md](firewall-rules.md) | Rule design and order, the `RFC1918` alias, anti-lockout, per-segment rule tables, compensating controls and accepted risks |
| [testing.md](testing.md) | Test method, commands, results with Live View log evidence, how to read the log rows |
| [findings.md](findings.md) | All 14 findings, including mistakes and how I fixed them |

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

## Key Findings

Four highlights. All 14 are in [findings.md](findings.md).

- **Default interface assignment was reversed.** OPNsense put LAN on my home network and WAN on the management segment. I caught it at the console before configuring anything.
- **Self-inflicted GUI lockout.** I applied a WAN change before adding the admin allow rule and lost the GUI. I recovered through the Proxmox VM console. Lesson: add the allow rule before applying.
- **A default allow rule survived my first clean-up.** The IPv4 "allow LAN to any" rule was still above my MGMT block rule, so the block could never match. A rule-list review caught it.
- **Passing rules leave no evidence unless logging is on.** My first test allow rule had logging off, so a pass would have produced no log row. Lesson: turn on logging for any rule a test depends on.

## Next Steps

Open items before this phase is closed, or carried into later phases:

- Run T01 from `attacker-deb01` and `mgmt-deb01`.
- Run T01 and T04 from the SIEM segment once the Wazuh host exists (Phase 04).
- Run T10 once a second device is on the home network.
- Verify the OPNsense and Debian installer **signatures** (OPNsense `.sig` with its published public key; Debian `SHA512SUMS.sign` with `gpg`), so the check covers a compromised mirror and not only a corrupted download.
- Delete the disabled ATTACKER to VICTIM SSH test rule.
- Narrow or remove the "temp internet" rules on VICTIM and MGMT before the attack-simulation phase.
- Replace the WAN GUI rule with access through a jump host on MGMT.
