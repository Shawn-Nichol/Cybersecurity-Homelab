# Phase 02 – Testing and Evidence

[← Back to Phase 02 overview](README.md)

The expected results and the pass/fail scorecard are in the [Verification](README.md#verification) table on the overview page.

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
