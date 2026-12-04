# Network diagram: 9 devices, 13 links

Generated 2026-12-04T02:18:12+00:00. Open `network-diagram.drawio` in draw.io (app.diagrams.net: File > Open from > Device); its pages are: Scenario-2 (2.1/2.2/2.3): Physical (L1), Scenario-2 (2.1/2.2/2.3): Subnets (L3).

| Link kind | Count | How it was found |
|---|---|---|
| Neighbor link | 0 | The device reported it (CDP or LLDP) |
| Subnet link | 0 | Two interfaces share a /30 or /31 subnet; no neighbor protocol saw it |
| Tunnel | 0 | Two tunnel interfaces share a subnet |
| Spreadsheet | 13 | Your CSV |

## Device roles to confirm

The layout uses each device's role (provider, edge, firewall, core, distribution, access). These were guessed or are missing; confirm with the tag command (it writes the inventory only with --write, after you approve):

- Host-A: no role: `diagram.py tag --device Host-A --role <provider|edge|firewall|core|distribution|access>`
- Host-B: no role: `diagram.py tag --device Host-B --role <provider|edge|firewall|core|distribution|access>`
- MGMT-SRV: no role: `diagram.py tag --device MGMT-SRV --role <provider|edge|firewall|core|distribution|access>`
- UserAcc-1A: no role: `diagram.py tag --device UserAcc-1A --role <provider|edge|firewall|core|distribution|access>`
- UserAcc-1B: no role: `diagram.py tag --device UserAcc-1B --role <provider|edge|firewall|core|distribution|access>`
- UserAcc-2A: no role: `diagram.py tag --device UserAcc-2A --role <provider|edge|firewall|core|distribution|access>`
- UserAcc-2B: no role: `diagram.py tag --device UserAcc-2B --role <provider|edge|firewall|core|distribution|access>`

## PDF and SVG copies

draw.io Desktop isn't installed, so no PDF or SVG copy was made. The .drawio file opens in app.diagrams.net with nothing installed.

## Preview (physical links)

![Physical (L1) preview](network-diagram-preview.svg)

The same links as a Mermaid graph, for viewers that don't show SVG:

```mermaid
graph TD
  subgraph s0["not in inventory"]
    n0["Core-1A"]
    n1["Core-1B"]
    n2["Host-A"]
    n3["Host-B"]
    n4["MGMT-SRV"]
    n5["UserAcc-1A"]
    n6["UserAcc-1B"]
    n7["UserAcc-2A"]
    n8["UserAcc-2B"]
  end
  n0 ---|"Gi0/1 - Gi0/1"| n1
  n0 ---|"Gi0/2 - Gi0/2"| n1
  n0 ---|"Gi0/3 - Gi0/3"| n5
  n0 ---|"Gi1/0 - Gi0/3"| n8
  n0 ---|"Gi1/1 - eth1"| n4
  n1 ---|"Gi0/3 - Gi0/3"| n7
  n1 ---|"Gi1/0 - Gi0/3"| n6
  n2 ---|"eth1 - Gi1/0"| n6
  n3 ---|"eth1 - Gi1/0"| n7
  n5 ---|"Gi0/1 - Gi0/1"| n6
  n5 ---|"Gi0/2 - Gi0/2"| n6
  n7 ---|"Gi0/1 - Gi0/1"| n8
  n7 ---|"Gi0/2 - Gi0/2"| n8
  linkStyle 0 stroke:#1E8449
  linkStyle 1 stroke:#1E8449
  linkStyle 2 stroke:#1E8449
  linkStyle 3 stroke:#1E8449
  linkStyle 4 stroke:#1E8449
  linkStyle 5 stroke:#1E8449
  linkStyle 6 stroke:#1E8449
  linkStyle 7 stroke:#1E8449
  linkStyle 8 stroke:#1E8449
  linkStyle 9 stroke:#1E8449
  linkStyle 10 stroke:#1E8449
  linkStyle 11 stroke:#1E8449
  linkStyle 12 stroke:#1E8449
```
