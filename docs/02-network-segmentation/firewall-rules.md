# Phase 02 – Firewall Rules

[← Back to Phase 02 overview](README.md)

Rule design, the per-segment rule sets, and the controls and risks I accepted. The tests that prove these rules are in [testing.md](testing.md).

## Alias

I created an alias `RFC1918` (type Network(s)) containing `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, so the block rules read "block to RFC1918" instead of listing prefixes. The Loaded# column in the alias list was blank for this row, so I confirmed the alias under Firewall → Diagnostics → Aliases, where it listed the three ranges (observed; no screenshot).

![RFC1918 alias defined (type Network(s), three ranges)](images/13-alias-rfc1918.png)

*Firewall → Aliases: `RFC1918`, type Network(s), with the three private ranges. The Loaded# cell is blank, which is why I checked Diagnostics instead.*

## Anti-lockout rule

While preparing the MGMT clean-up I checked Firewall → Settings → Advanced and found **Disable administration anti-lockout rule** ticked, which I had set earlier in the build. I unticked it and saved. The automatically generated rules on MGMT then listed two "anti-lockout rule" entries (TCP to This Firewall, ports 80 and 443). That keeps GUI access on MGMT available even after the default allow rules are removed. I also added my own explicit MGMT rule for the GUI ([MGMT rules](#mgmt) below) so the access path does not depend on the generated rule alone.

![Anti-lockout rule enabled and listed under automatically generated rules (other generated rules redacted)](images/14b-anti-lockout-enabled.png)

*Automatically generated rules after re-enabling the anti-lockout: two MGMT entries, TCP to This Firewall on 80 and 443. Other generated rules are redacted.*

## Rule design

Rules on OPNsense are evaluated per interface on traffic entering it, first match wins, and the default is deny. Every segment gateway address is itself RFC1918 space, so on each interface the narrow allows to the gateway sit **above** the block on RFC1918. If the block came first, ping and DNS to the firewall would also be blocked. On VICTIM and MGMT the broad "any" pass sits **below** the block, so it can never match private ranges. In the rule tables below, DNS is destination port 53 (OPNsense shows it as `domain`). "This Firewall" covers every address on the firewall, including the WAN address, so the ICMP and DNS allows also permit those two services to the WAN address from each segment. I accept that: they are the same services the firewall already offers on each gateway.

### VICTIM

| # | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | ICMP | VICTIM net | This Firewall | – | off | VICTIM ICMP to gateway |
| 2 | Pass | TCP/UDP | VICTIM net | This Firewall | 53 | off | VICTIM DNS to gateway |
| 3 | Block | any | VICTIM net | `RFC1918` | – | **on** | VICTIM block RFC1918 |
| 4 | Pass | any | VICTIM net | any | – | off | VICTIM temp internet |

![VICTIM rules](images/15-rules-victim.png)

*VICTIM interface rules in OPNsense, in the order above. The bell icons in the Commands column show logging is on only for the RFC1918 block.*

### ATTACKER and SIEM

The same three rules on each; the source is that segment's net, and there is no internet rule.

| # | Action | Protocol | Destination | Port | Log |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | This Firewall | 53 | off |
| 2 | Pass | ICMP | This Firewall | – | off |
| 3 | Block | any | `RFC1918` | – | **on** |

![ATTACKER rules](images/16-rules-attacker.png)

*ATTACKER interface rules: DNS and ICMP to the gateway, then the logged RFC1918 block, and no internet rule. Taken before the temporary T05 SSH test rule was added; [testing.md](testing.md#t05-one-rule-tested-blocked-allowed-blocked) shows the rule list with it disabled.*

![SIEM rules](images/17-rules-siem.png)

*SIEM interface rules: the same three rules as ATTACKER.*

### MGMT

These replace the two default "allow LAN to any" rules.

| # | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | ICMP | MGMT net | This Firewall | – | off | MGMT ICMP to gateway |
| 2 | Pass | TCP/UDP | MGMT net | This Firewall | 53 | off | MGMT DNS to gateway |
| 3 | Pass | TCP | MGMT net | This Firewall | 443 | off | MGMT to firewall GUI |
| 4 | Pass | TCP | MGMT net | VICTIM net | 22 | off | MGMT SSH to VICTIM |
| 5 | Block | any | MGMT net | `RFC1918` | – | **on** | MGMT block RFC1918 |
| 6 | Pass | any | MGMT net | any | – | off | MGMT temp internet |

I built the new MGMT rules first, applied them, then deleted the IPv4 and IPv6 default allow rules and applied again. I confirmed I could still reach the GUI through the WAN address afterwards.

![MGMT rules after removing the default allow rules](images/18-rules-mgmt.png)

*MGMT interface rules after the clean-up: the six rules above in order, with no default allow rules left. Only the RFC1918 block (red X) has logging on.*

## Compensating controls and accepted risks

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
