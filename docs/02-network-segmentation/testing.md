# Phase 02 – Testing and Evidence

[← Back to Phase 02 overview](README.md)

The expected results and the pass/fail scorecard are in the [Verification](README.md#verification) table on the overview page. This page shows how each test was run and the evidence behind it.

## Method

I ran each test from the Debian host on the segment under test, then confirmed the result in Firewall → Log Files → Live View. A timeout alone cannot tell a firewall block from a host that does not answer, so I counted a blocked test as passed only when the terminal result and a logged block row agreed. Live View timestamps are in UTC.

Commands are transcribed from my terminal, with home-network addresses replaced. Most tests use bash's built-in `/dev/tcp` to open a TCP port without extra tools:

```
timeout 5 bash -c '</dev/tcp/<address>/<port>'; echo "exit: $?"
```

Exit `0` means connected, `1` means refused, and `124` means the attempt timed out.

**Reading the log rows.** A blocked TCP attempt produced 5 log rows with the same source port. I read that as one connection attempt retransmitting its first packet about once a second until my 5-second timeout, not five separate connections. A passed connection produced one row, because only the first packet of a connection is logged. Pass rules to the gateway and the temporary internet rules are not logged, so tests that pass through them leave no row.

## Results Summary

| ID | From | Terminal result | Live View |
|---|---|---|---|
| T01 | VICTIM | 2 of 2 replies from `10.10.30.1`; `debian.org` resolved to an IPv4 address | No row (gateway pass rules are not logged) |
| T02 | VICTIM | `HTTP/2 302` | No row (temporary internet rule is not logged) |
| T03 | VICTIM | 100% packet loss to the home router | 5 ICMP rows, VICTIM In, block, label `VICTIM block RFC1918` |
| T04 | VICTIM | `curl: (28) Connection timed out after 5002 milliseconds` | 5 TCP rows to the Proxmox host :8006, same label |
| T04 | ATTACKER | curl exit 28 | 5 TCP rows to :8006, label `ATTACKER block RFC1918` |
| T05a | ATTACKER | exit 124 | 5 TCP rows to `10.10.30.170:22`, label `ATTACKER block RFC1918` |
| T05b | ATTACKER (rule enabled) | exit 0 | 1 pass row, label `ATTACKER to VICTIM SSH`, plus a matching VICTIM Out pass row |
| T05c | ATTACKER (rule disabled again) | exit 124 | 5 block rows to `10.10.30.170:22` |
| T06 | ATTACKER | exit 124 | 5 TCP rows to `10.10.40.10:443`, label `ATTACKER block RFC1918` |
| T07 | ATTACKER | exit 124 | 5 TCP rows to `10.10.20.1:443`, same label |
| T08a | MGMT | exit 0 | Pass row on MGMT to `10.10.30.170:22`, label `MGMT SSH to VICTIM` |
| T08b | VICTIM | exit 124 | 5 TCP rows on VICTIM to `10.10.10.164:22`, label `VICTIM block RFC1918` |
| T09 | VICTIM | exit 124 | 5 TCP rows to `10.10.40.10:1514`, label `VICTIM block RFC1918` |

## Evidence by Test

### T01–T04 from VICTIM: gateway, internet, home router, Proxmox

Checks that VICTIM can use its gateway and the internet, but cannot reach the home router or the Proxmox web UI.

```
# victim-deb01
ping -c 2 -W 2 10.10.30.1 | tail -n 2; getent ahostsv4 debian.org | head -n1   # T01
curl -4 -sS -I -m 10 https://debian.org | head -n 1                            # T02
ping -c 2 -W 2 <home router> | tail -n 2                                       # T03
curl -4 -sS -k -m 5 -o /dev/null https://<Proxmox host>:8006                   # T04
```

![victim-deb01 terminal: T01 to T04](images/23-victim-t01-t04.png)

*victim-deb01 terminal. T01: 0% packet loss to the gateway and `debian.org` resolves. T02: `HTTP/2 302` from the internet. T03: 100% packet loss to the home router. T04: curl times out on the Proxmox host.*

![Live View: VICTIM blocks to the home router and Proxmox host, home-network addresses redacted](images/24-victim-t03-t04-liveview.png)

*Live View filtered on 10.10.30. The five ICMP rows are T03 (home router) and the five TCP rows from one source port are T04 (Proxmox host). All are blocked by `VICTIM block RFC1918`, which shows the timeouts came from the firewall and not from the targets. T01 and T02 leave no rows because those pass rules are not logged.*

### T04–T07 from ATTACKER: Proxmox, VICTIM, SIEM, firewall GUI

Checks that ATTACKER cannot reach the Proxmox host, another lab segment, or the firewall's own GUI.

```
# attacker-deb01
curl -4 -sS -k -m 5 -o /dev/null https://<Proxmox host>:8006; echo "exit: $?"   # T04
timeout 5 bash -c '</dev/tcp/10.10.30.170/22'; echo "exit: $?"                 # T05a
timeout 5 bash -c '</dev/tcp/10.10.40.10/443'; echo "exit: $?"                 # T06
timeout 5 bash -c '</dev/tcp/10.10.20.1/443'; echo "exit: $?"                  # T07
```

![attacker-deb01 terminal: T04 to T07](images/28-attacker-t04-t07.png)

*attacker-deb01 terminal. T04 ends with curl exit 28 (timeout); T05a, T06 and T07 all end with exit 124 (timeout).*

![Live View: ATTACKER blocks filtered by label contains RFC1918](images/27-attacker-blocks-liveview.png)

*Live View filtered on the ATTACKER host and `label contains RFC1918`. Reading from the bottom: five rows to the Proxmox host (T04, destination redacted), five to `10.10.30.170:22` (T05a), five to `10.10.40.10:443` (T06) and five to the firewall's own gateway address `10.10.20.1:443` (T07). Each group shares one source port, so each is a single connection attempt.*

### T05: one rule tested blocked, allowed, blocked

Shows that the block in T05a was caused by the rules and nothing else. I added a logged ATTACKER to VICTIM SSH rule, ran the same command (T05b), disabled the rule and ran it again (T05c). The T05a block is in the screenshot above.

```
# attacker-deb01, run twice: rule enabled, then rule disabled
timeout 5 bash -c '</dev/tcp/10.10.30.170/22'; echo "exit: $?"                 # T05b, T05c
```

![attacker-deb01 terminal: T05b enabled then disabled](images/30-attacker-t05b-terminal.png)

*attacker-deb01 terminal. The first run (rule enabled) ends with exit 0, a connection. The second run, after I disabled the rule, ends with exit 124. I echoed both runs as "T05b"; the second is T05c.*

![Live View: T05b pass row with the test rule enabled](images/29b-attacker-t05b-liveview.png)

*Live View filtered on the label `ATTACKER to VICTIM SSH`: one green pass row from the ATTACKER host to `10.10.30.170:22`. One row because only the first packet of an allowed connection is logged.*

![Live View: T05 blocked, allowed, blocked](images/29-attacker-t05-liveview.png)

*Live View filtered on the ATTACKER host, newest first. The two green rows are T05b: the pass on ATTACKER In, and the matching VICTIM Out row where the firewall forwards the packet. The five red rows above them are T05c, blocked again by `ATTACKER block RFC1918` once the rule was disabled. The bottom row is an unplanned NTP attempt (see below).*

![ATTACKER rules after T05: test rule disabled](images/31-attacker-rules-after-t05.png)

*The ATTACKER rule list after T05. The `ATTACKER to VICTIM SSH` rule is greyed out (disabled), between the gateway allows and the RFC1918 block.*

### T08: one-way SSH between MGMT and VICTIM

Checks that MGMT can open SSH to VICTIM, but VICTIM cannot open SSH back to MGMT.

```
# mgmt-deb01
timeout 5 bash -c '</dev/tcp/10.10.30.170/22'; echo "exit: $?"                 # T08a
# victim-deb01
timeout 5 bash -c '</dev/tcp/10.10.10.164/22'; echo "exit: $?"                 # T08b
```

![mgmt-deb01 terminal: T08a](images/36-t08a-mgmt-terminal.png)

*mgmt-deb01 terminal, T08a: exit 0, the connection to VICTIM on port 22 succeeded.*

![victim-deb01 terminal: T08b](images/37-t08b-victim-terminal.png)

*victim-deb01 terminal, T08b: exit 124, the connection to MGMT on port 22 timed out.*

![Live View: T08a pass and T08b blocks](images/38-t08-liveview.png)

*Live View filtered on the MGMT host. T08a is the green `MGMT SSH to VICTIM` pass row with its matching VICTIM Out row. T08b is the five red rows above, VICTIM to `10.10.10.164:22`, blocked by `VICTIM block RFC1918`. The other green rows at the bottom are routine: the DHCP lease and pings from the firewall.*

### T09: VICTIM to the future SIEM

Checks that VICTIM cannot reach the Wazuh agent port (1514) on the SIEM segment. No SIEM host exists yet, so the log rows, not the timeout, are the evidence.

```
# victim-deb01
timeout 5 bash -c '</dev/tcp/10.10.40.10/1514'; echo "exit: $?"                # T09
```

![victim-deb01 terminal: T09](images/33-victim-t09-terminal.png)

*victim-deb01 terminal, T09: exit 124 (timeout).*

![Live View: VICTIM block to SIEM :1514 (T09)](images/32-victim-t09-liveview.png)

*Live View filtered on the VICTIM host: five rows from one source port to `10.10.40.10:1514`, blocked by `VICTIM block RFC1918`.*

### Unplanned observation: ATTACKER and NTP

`attacker-deb01` tried to reach many different public NTP servers (UDP 123) about every 10 seconds. Each attempt was blocked with the label `Default deny / state violation rule`, not my block rule, because the destination is not private space and ATTACKER has no internet rule. That is consistent with ATTACKER having no path to the internet, although it was not a planned test. One of these rows is at the bottom of the T05 Live View screenshot above.

## What the Tests Do and Do Not Show

- **T06 and T09** show that the firewall dropped the traffic, not that a service refused it, because no host exists on the SIEM segment yet. The log rows are the evidence.
- **T05a–c** show the same connection blocked, allowed and blocked again as I enabled and disabled one logged rule.
- **T08** shows a one-directional policy: MGMT can reach VICTIM on SSH and VICTIM cannot reach MGMT.
- **Not yet run:** T01 from ATTACKER and MGMT, T01 and T04 from the SIEM segment, and T10. See [Next Steps](README.md#next-steps).
