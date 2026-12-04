# Network diagram: 4 devices, 3 links

Generated 2026-12-04T02:18:12+00:00. Open `network-diagram.drawio` in draw.io (app.diagrams.net: File > Open from > Device); its pages are: Scenario-1: Physical (L1), Scenario-1: Subnets (L3).

| Link kind | Count | How it was found |
|---|---|---|
| Neighbor link | 0 | The device reported it (CDP or LLDP) |
| Subnet link | 0 | Two interfaces share a /30 or /31 subnet; no neighbor protocol saw it |
| Tunnel | 0 | Two tunnel interfaces share a subnet |
| Spreadsheet | 3 | Your CSV |

## Device roles to confirm

The layout uses each device's role (provider, edge, firewall, core, distribution, access). These were guessed or are missing; confirm with the tag command (it writes the inventory only with --write, after you approve):

- UserAcc-1: no role: `diagram.py tag --device UserAcc-1 --role <provider|edge|firewall|core|distribution|access>`
- UserAcc-2: no role: `diagram.py tag --device UserAcc-2 --role <provider|edge|firewall|core|distribution|access>`

## PDF and SVG copies

draw.io Desktop isn't installed, so no PDF or SVG copy was made. The .drawio file opens in app.diagrams.net with nothing installed.

## Preview (physical links)

![Physical (L1) preview](network-diagram-preview.svg)

The same links as a Mermaid graph, for viewers that don't show SVG:

```mermaid
graph TD
  subgraph s0["not in inventory"]
    n0["Core-1"]
    n1["MGMT-RTR"]
    n2["UserAcc-1"]
    n3["UserAcc-2"]
  end
  n0 ---|"Gi0/1 - Gi0/1"| n2
  n0 ---|"Gi0/2 - Gi0/1"| n3
  n1 ---|"Gi0/1 - Gi0/2"| n2
  linkStyle 0 stroke:#1E8449
  linkStyle 1 stroke:#1E8449
  linkStyle 2 stroke:#1E8449
```
