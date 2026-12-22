# Enterprise Network Design Lab

Reference architecture and sanitized lab exercises for segmented office networks.

## Lab scope
- Core/distribution/access topology and redundant uplinks
- VLAN and 802.1Q trunk planning
- Management, user, voice, guest and server segmentation
- Inter-VLAN routing and firewall policy boundaries
- Wireless SSID-to-VLAN mapping
- Monitoring, documentation and change-control

## Example VLAN plan
| VLAN | Name | Purpose | Example subnet |
|---|---|---|---|
| 10 | USERS | Corporate endpoints | 10.10.10.0/24 |
| 20 | SERVERS | Internal services | 10.10.20.0/24 |
| 30 | VOICE | IP phones | 10.10.30.0/24 |
| 40 | GUEST | Guest internet | 10.10.40.0/24 |
| 99 | MGMT | Network management | 10.10.99.0/24 |

All addressing is documentation-only RFC1918 lab space. Adapt to the actual design.
