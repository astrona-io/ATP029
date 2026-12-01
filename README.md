# ATP029 — Networking Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. The track has no certification exam, so
the domains and weights are Astrona's own and `examPreparation` is off.

The track is for new starters who know a little Linux (Linux Fundamentals)
and want to explain how traffic gets from A to B, read addresses and DNS, and
troubleshoot a broken connection layer by layer.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | How Networks Work | 10 % | [ATS154](https://github.com/astrona-io/ATS154) | Draft, labs not yet tested |
| STG002 | IP Addressing | 20 % | [ATS155](https://github.com/astrona-io/ATS155) | Draft, labs not yet tested |
| STG003 | Ports, TCP And UDP | 15 % | [ATS156](https://github.com/astrona-io/ATS156) | Draft, labs not yet tested |
| STG004 | Name Resolution And DNS | 20 % | [ATS157](https://github.com/astrona-io/ATS157) | Draft, labs not yet tested |
| STG005 | Routing, NAT And Firewalls | 15 % | [ATS158](https://github.com/astrona-io/ATS158) | Draft, labs not yet tested |
| STG006 | HTTP, Load Balancing And Troubleshooting | 20 % | [ATS159](https://github.com/astrona-io/ATS159) | Draft, labs not yet tested |

Labs run in Ubuntu 24.04 QEMU virtual machines; several labs join two or
three VMs on lab network segments. Tool versions are the Ubuntu 24.04
packages (iproute2 6.1.0, curl 8.5.0, dig 9.18, nginx 1.24.0) and CoreDNS
1.15.0 for the lab DNS server. Facts are checked against the RFCs and the
manual pages of the tools.

Out of scope for the whole track: BGP, VLAN configuration, VPN setup and deep
packet analysis.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository. That file is not added
yet.
