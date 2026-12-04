# Phase 02 – Build and Configuration

[← Back to Phase 02 overview](README.md)

How the firewall, segments, DHCP and test hosts were built. The rule design lives in [firewall-rules.md](firewall-rules.md) and the tests in [testing.md](testing.md).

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

*Proxmox → pve → System → Network. Only `vmbr0` has a port (`nic0`) and an address; `vmbr1` to `vmbr4` have no ports and no CIDR, so they exist only inside the host. The comments name each lab segment.*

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

*`sha256sum` run on the node against the downloaded image.*

![Published SHA-256 on the OPNsense download page](images/03b-iso-checksum-website.png)

*The OPNsense download page for the same image and mirror (LeaseWeb, Montreal). The published hash at the bottom matches the one above. The page's own note says a checksum next to the image does not prove authenticity on a given mirror.*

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

*VM 100 hardware before the install: 4 GiB with ballooning off, 2 cores of type `host`, q35, a 32 GB raw disk, and `net0` to `net4` on `vmbr0` to `vmbr4` in order. The installer ISO is still attached here; I removed it after the install.*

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

The WAN first received an address by DHCP from my home router. I then moved it to a static address outside the router's DHCP pool, set the upstream gateway to the router, and set the router as the DNS server. I disabled DHCPv6 in the console and later set IPv6 to None in the web interface (see [Findings 3](findings.md)).

Hardware checksum offload, TCP segmentation offload, and large receive offload are disabled under Interfaces → Settings, which is standard for a virtualized firewall. I also ticked "Turn off IPv6" on the same page to disable IPv6 system-wide, since the lab does not use it.

![OPNsense Interfaces > Settings with the three offload options disabled and IPv6 turned off](images/04b-interfaces-settings.png)

*Interfaces → Settings: the three hardware offload options are disabled and "Turn off IPv6" is ticked.*

![OPNsense Interfaces > Assignments (MAC addresses blurred)](images/04-interfaces-assigned.png)

*Interfaces → Assignments after the fix: `wan` is on `vtnet0` (home network) and `lan` is on `vtnet1` (management).*

![OPNsense console menu with WAN address and certificate fingerprint redacted](images/05b-console-menu.png)

*The OPNsense console after IPv6 was set to None. LAN (`vtnet1`) is 10.10.10.1/24 and the WAN (`vtnet0`) now shows only an IPv4 line. WAN address and HTTPS fingerprint are redacted.*

### WAN access and rules

My workstation is on the same network as the firewall's WAN. To reach the GUI from the WAN side I added one WAN rule ([Findings 2](findings.md) describes the lockout this caused the first time):

| Action | Protocol | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | TCP | single admin workstation (/32) | This Firewall | 443 | Admin workstation to firewall GUI |

![WAN rule list: single admin workstation to firewall GUI on 443](images/07-wan-rules.png)

*Firewall → Rules → WAN: one pass rule, TCP from a single /32 to This Firewall on https. Everything else arriving on the WAN falls to default deny.*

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

*OPNsense side of the check: each identifier and description against its `vtnet` device. The MAC address after each device is redacted.*

![Proxmox VM 100 hardware: each NIC on its intended bridge (MACs redacted)](images/11b-vm-nic-mapping.png)

*Proxmox side of the check: `net0` to `net4` on `vmbr0` to `vmbr4`. I matched the (redacted) MAC on each line to the one OPNsense showed for the same `vtnet`. The ISO is detached, so the VM boots from disk.*

![OPNsense Interfaces > Overview: four lab interfaces with static addresses (WAN row redacted)](images/12-interface-ip-config.png)

*Interfaces → Overview: each lab interface has its static gateway address (.1/24) and a connected route for its subnet, with no IPv6 address.*

### DHCP

MGMT already received addresses from **Dnsmasq DNS & DHCP** (range 10.10.10.100–.199, Dnsmasq DNS on port 53053 so it does not clash with Unbound on 53). Kea DHCP is installed but disabled with no subnets. I did not enable Kea, to avoid two DHCP servers on one segment. I added ATTACKER and VICTIM to the Dnsmasq interface list and created a range on each:

| Interface | Start | End |
|---|---|---|
| MGMT | 10.10.10.100 | 10.10.10.199 |
| ATTACKER | 10.10.20.100 | 10.10.20.199 |
| VICTIM | 10.10.30.100 | 10.10.30.199 |

OPNsense generated the "allow access to DHCP server" rules for ATTACKER and VICTIM automatically once the ranges existed, so I added no manual DHCP rules. SIEM has no range; hosts there will use static addresses so Wazuh agents have a stable manager IP. Each test host received a lease inside its range (see [Test hosts](#test-hosts) below).

![Dnsmasq DHCP ranges for MGMT, ATTACKER and VICTIM](images/19-dhcp-ranges.png)

*Services → Dnsmasq DNS & DHCP → DHCP ranges: .100 to .199 on MGMT, ATTACKER and VICTIM. SIEM has no range.*

### Test hosts

For the traffic tests I used small Debian VMs, one per segment, so a blocked connection can only be the firewall rule and not an application or AD issue. Windows hosts and Active Directory come in Phase 03.

**Installer.** I downloaded the Debian 13.8.0 amd64 netinst ISO to the node with a hash set on the download, taken from Debian's `SHA512SUMS` file. Proxmox reported `checksum verified` and the task ended `TASK OK`. As with OPNsense, this detects a corrupted download, not a compromised mirror. Turbo Boost was off (`no_turbo` = 1) when I checked at the start of the session.

![Proxmox download task log: Debian netinst checksum verified](images/20-debian-iso-verified.png)

*Proxmox download task for the Debian netinst ISO. The last lines show `calculating checksum...OK, checksum verified` and `TASK OK`.*

**VICTIM host.** I built `victim-deb01` (VM 101) with 1 core (type `host`), 1 GiB RAM with ballooning off, an 8 GiB raw disk on Btrfs-backed storage with discard on, and one VirtIO NIC on `vmbr3` with the Proxmox firewall off. I did a minimal install with the SSH server and no desktop. The installer obtained a DHCP lease and reached the Debian mirror through the VICTIM rules, which was the first working end-to-end check of DHCP, DNS and the temporary internet rule. `curl` was not installed by default, so I added it with `apt`.

**ATTACKER and MGMT hosts.** I cloned `victim-deb01` from its `fresh-install` snapshot (full clone, raw, Btrfs-backed storage) to make `attacker-deb01` (VM 102, `vmbr2`) and `mgmt-deb01` (VM 103, `vmbr1`). Proxmox gave each clone a new MAC address. On each clone I changed the hostname and `/etc/hosts`, removed and regenerated the SSH host keys (`ssh-keygen -A`), and created a new machine ID, so the clones do not look identical.

| Host | VM | Bridge | Segment | Lease observed |
|---|---|---|---|---|
| `mgmt-deb01` | 103 | `vmbr1` | MGMT | 10.10.10.164 |
| `attacker-deb01` | 102 | `vmbr2` | ATTACKER | 10.10.20.139 |
| `victim-deb01` | 101 | `vmbr3` | VICTIM | 10.10.30.170 |

Each host's default route pointed at its segment gateway (`.1`), set by DHCP. I took a `fresh-install` snapshot of each VM (RAM not included).

For each host below, the hardware screenshot shows the single NIC on the right bridge, and the terminal shows the address it received.

**victim-deb01 (VICTIM)**

![victim-deb01 hardware: NIC on vmbr3 (MAC redacted)](images/21-victim-vm-hardware.png)

*VM 101: 1 GiB, 1 core, 8 GB raw disk, one NIC on `vmbr3`.*

![victim-deb01 lease inside the VICTIM range](images/22-victim-dhcp-lease.png)

*`ip -br a`: `ens18` has 10.10.30.170/24, inside the VICTIM range.*

**attacker-deb01 (ATTACKER)**

![attacker-deb01 hardware: NIC on vmbr2 (MAC redacted)](images/25-attacker-vm-hardware.png)

*VM 102, cloned from VM 101: same size, one NIC on `vmbr2`.*

![attacker-deb01 lease inside the ATTACKER range](images/26-attacker-dhcp-lease.png)

*`ip -br a` and `ip route`: 10.10.20.139/24 from DHCP, default route via 10.10.20.1.*

**mgmt-deb01 (MGMT)**

![mgmt-deb01 hardware: NIC on vmbr1 (MAC redacted)](images/34-mgmt-vm-hardware.png)

*VM 103, cloned from VM 101: same size, one NIC on `vmbr1`.*

![mgmt-deb01 lease inside the MGMT range](images/35-mgmt-dhcp-lease.png)

*`ip -br a` and `ip route`: 10.10.10.164/24 from DHCP, default route via 10.10.10.1.*

## Snapshots and backups

I take a Proxmox snapshot of VM 100 (RAM not included) before each risky change. Current list: `base-config`, `interfaces-added`, `segment-rules`, `mgmt-rules`, `dhcp-added`. I retook `mgmt-rules` after fixing a rule-removal error (see [Findings 8](findings.md)), so it reflects the clean MGMT rule set. Each test VM (101, 102, 103) has its own `fresh-install` snapshot. I also made encrypted backups of the Proxmox configuration, kept offline. I did not commit any backup or the OPNsense `config.xml`, because they contain credential hashes and keys.

![Proxmox snapshot list for VM 100](images/10-snapshot-list.png)

*VM 100 snapshot list, taken early in the build when only `base-config` existed. The later snapshots listed above were added after this screenshot.*
