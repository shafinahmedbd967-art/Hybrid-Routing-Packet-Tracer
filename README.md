<div align="center">

# 🌐 Hybrid Network with Static and Dynamic Routing

**10 routers · 11 LANs · 34 devices · static routes at the edge, RIP v2 in the core**

A Cisco Packet Tracer project that mixes two kinds of routing in one network,<br>
then proves which route a router trusts when it has both.

<br>

[![Live demo](https://img.shields.io/badge/▶_Live_demo-Open_in_browser-6C4CF0?style=for-the-badge)](https://shafinahmedbd967-art.github.io/Hybrid-Routing-Packet-Tracer/)
[![Packet Tracer file](https://img.shields.io/badge/⬇_Packet_Tracer-Download_.pkt-E8920C?style=for-the-badge)](packet-tracer/Hybrid_Routing_Project08.pkt)
[![Topology](https://img.shields.io/badge/🗺_Topology-See_the_network-EF4B5A?style=for-the-badge)](#the-network)

![Status](https://img.shields.io/badge/status-completed-14A36B?style=flat-square)
![All tests](https://img.shields.io/badge/tests-4%2F4_passed-14A36B?style=flat-square)
![Demo](https://img.shields.io/badge/demo-live-6C4CF0?style=flat-square)
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![RIP v2](https://img.shields.io/badge/routing-RIP_v2_%2B_static-E8920C?style=flat-square)
![Course](https://img.shields.io/badge/CSE322-Computer_Networks_Lab-4B5470?style=flat-square)
![Semester](https://img.shields.io/badge/Summer-2025-4B5470?style=flat-square)

<br>

<img src="images/packet-demo.gif" alt="A packet travelling from PC6 to PC12 in the interactive demo" width="100%">

<sub>A ping from PC6 to PC12 in the live demo. Click any two devices there to send your own.</sub>

</div>

<br>

### At a glance

<table>
<tr>
<td align="center" width="25%"><h3>10</h3>Cisco 1841 routers<br><sub>6 RIP v2 · 4 static</sub></td>
<td align="center" width="25%"><h3>11</h3>LANs<br><sub>each behind its own switch</sub></td>
<td align="center" width="25%"><h3>34</h3>end devices<br><sub>PCs, laptops, servers</sub></td>
<td align="center" width="25%"><h3>9</h3>serial links<br><sub>one network each</sub></td>
</tr>
</table>

| What it shows | How |
|---|---|
| 🔀 **Hybrid routing** | Static routes on edge routers R3, R8, R9, R10, RIP v2 between the core routers |
| ⚖️ **Route preference** | When a router has both, the static route (AD 1) beats RIP (AD 120) |
| 🔁 **Automatic fallback** | Remove the static routes and the same routers switch to RIP by themselves |
| 🖥️ **Services** | Web, database and FTP servers on R1, with a web page opened from PC8 |
| ✅ **Full connectivity** | Every test ping across the network succeeded |

---

## Contents

- [The network](#the-network)
- [Why mix static and dynamic routing](#why-mix-static-and-dynamic-routing)
- [Router roles](#router-roles)
- [IP addressing plan](#ip-addressing-plan)
- [The administrative distance test](#the-administrative-distance-test)
- [Tests and results](#tests-and-results)
- [The interactive demo](#the-interactive-demo)
- [Open the project in Packet Tracer](#open-the-project-in-packet-tracer)
- [Problems I ran into](#problems-i-ran-into)
- [What could be added next](#what-could-be-added-next)
- [Repository layout](#repository-layout)

---

## The network

![The full topology in Cisco Packet Tracer](images/packet-tracer-topology.png)

Each coloured area is one LAN: a switch, its PCs or servers, and the router port that acts as their gateway. The red lines are serial links between routers.

R1 sits in the middle and every branch hangs off it:

```
                    R8                      R10
                    |                        |
     R9 ─── R3 ─── R2 ──────────── R1 ───────┘
                                    │
                                    R4 ─── R5 ─── R6 ─── R7
```

- **Left branch:** R1 → R2, then R2 → R8 and R2 → R3 → R9
- **Right branch:** R1 → R4 → R5 → R6 → R7, the longest chain at 4 hops
- **R10** connects straight to R1
- **R1** also serves two LANs of its own: the PCs on 101.0.0.0 and the servers on 110.0.0.0

## Why mix static and dynamic routing

| | Static routing | Dynamic routing (RIP v2) |
|---|---|---|
| How routes get there | An admin types every route by hand | Routers tell each other what they know |
| When a link changes | Nothing changes until someone edits the routes | Routers update themselves |
| Overhead | None, no routing updates | Periodic updates every 30 seconds |
| Works best | At the edge, where there is only one way out | In the core, where paths can change |

A hybrid design uses each one where it fits. The edge routers R3, R8, R9 and R10 have simple, fixed paths, so static routes keep them predictable. The core routers share many networks and benefit from learning them automatically through RIP.

## Router roles

| Router | Routing | Connected to | LAN behind it |
|---|---|---|---|
| R1 | RIP v2 | R2, R4, R10 | 101.0.0.0 (PCs) and 110.0.0.0 (servers) |
| R2 | RIP v2 | R1, R3, R8 | 102.0.0.0 |
| R3 | **Static** | R2, R9 | 103.0.0.0 |
| R4 | RIP v2 | R1, R5 | 104.0.0.0 |
| R5 | RIP v2 | R4, R6 | 105.0.0.0 |
| R6 | RIP v2 | R5, R7 | 106.0.0.0 |
| R7 | RIP v2 | R6 | 107.0.0.0 |
| R8 | **Static** | R2 | 108.0.0.0 |
| R9 | **Static** | R3 | 109.0.0.0 |
| R10 | **Static** | R1 | 192.168.100.0 |

RIP v2 was set up with `no auto-summary`, so routers advertise the real networks instead of summarising them.

## IP addressing plan

**LANs.** The router port is always `.1`, PCs start at `.10`.

| LAN | Router | Gateway | Devices |
|---|---|---|---|
| 101.0.0.0/8 | R1 | 101.0.0.1 | PC8 .10, PC9 .11, Laptop4 .12 |
| 110.0.0.0/8 | R1 | 110.0.0.1 | Server1 .10 (web), Server2 .11, Server3 .12 |
| 102.0.0.0/8 | R2 | 102.0.0.1 | PC6 .10, PC7 .11, Laptop3 .12 |
| 103.0.0.0/8 | R3 | 103.0.0.1 | PC2 .10, PC3 .11, Laptop1 .12 |
| 104.0.0.0/8 | R4 | 104.0.0.1 | PC14 .10, PC15 .11, Laptop7 .12 |
| 105.0.0.0/8 | R5 | 105.0.0.1 | PC16 .10, PC17 .11, Laptop8 .12, PC25 .13 |
| 106.0.0.0/8 | R6 | 106.0.0.1 | PC19 .10, PC18 .11, Laptop9 .12 |
| 107.0.0.0/8 | R7 | 107.0.0.1 | PC21 .10, PC20 .11, Laptop10 .12 |
| 108.0.0.0/8 | R8 | 108.0.0.1 | PC4 .10, PC5 .11, Laptop2 .12 |
| 109.0.0.0/8 | R9 | 109.0.0.1 | PC0 .10, PC1 .11, Laptop0 .12 |
| 192.168.100.0/24 | R10 | 192.168.100.1 | PC12 .10, PC13 .11, Laptop6 .12 |

**Serial links.** One network per link.

| Link | Network | Addresses |
|---|---|---|
| R1 – R2 | 10.0.0.0 | R2 10.0.0.1, R1 10.0.0.2 |
| R2 – R3 | 11.0.0.0 | R3 11.0.0.1, R2 11.0.0.2 |
| R1 – R4 | 12.0.0.0 | R1 12.0.0.1, R4 12.0.0.2 |
| R4 – R5 | 13.0.0.0 | R4 13.0.0.1, R5 13.0.0.2 |
| R5 – R6 | 14.0.0.0 | R5 14.0.0.1, R6 14.0.0.2 |
| R6 – R7 | 15.0.0.0 | R6 15.0.0.1, R7 15.0.0.2 |
| R2 – R8 | 16.0.0.0 | R2 16.0.0.1, R8 16.0.0.2 |
| R3 – R9 | 17.0.0.0 | R9 17.0.0.1, R3 17.0.0.2 |
| R1 – R10 | 18.0.0.0 | R1 18.0.0.1, R10 18.0.0.2 |

## The administrative distance test

When a router learns the same network from two sources, it keeps the one with the lower **administrative distance** (AD). A lower AD means "trust this more".

| Route source | AD |
|---|---|
| Directly connected | 0 |
| **Static route** | **1** |
| **RIP** | **120** |

**What I tested.** R3 and R10 receive RIP updates and also have static routes to the same networks. I looked at their routing tables before and after removing the static routes.

| Static routes in place | Static routes removed |
|---|---|
| ![R3 with static routes](images/demo-r3-static-on.png) | ![R3 without static routes](images/demo-r3-static-off.png) |
| R3 uses `S` routes, `[1/0]` | R3 uses `R` routes, `[120/hops]` |
| Pings succeed | Pings still succeed |

*(Screenshots from the interactive demo.)*

**Result.** With both available, the routers used the static routes, even though RIP was advertising the same networks. Once the static routes were removed, they switched to the RIP routes on their own and traffic kept flowing. This is AD 1 beating AD 120, as expected.

How to read a route like `R 107.0.0.0/8 [120/6] via 11.0.0.2`:
- `R` means the route was learned from RIP (`S` = static, `C` = directly connected)
- `120` is the administrative distance
- `6` is the RIP metric: 6 routers to cross
- `via 11.0.0.2` is the next router the packet goes to

## Tests and results

Pings sent from Packet Tracer's simulation mode:

| From | To | What it checks | Result |
|---|---|---|---|
| PC2 (R3, static) | Laptop10 (R7, far end of RIP) | The longest path, crossing from static to RIP | ✅ Successful |
| PC6 (R2) | PC12 (R10, static) | RIP core to a static edge router | ✅ Successful |
| PC8 (R1) | Server1 | Reaching the server LAN | ✅ Successful |
| Router2 | Router7 | Router to router across the core | ✅ Successful |

**Web test.** PC8 opened `http://110.0.0.10` in its browser and Server1 returned the page:

![PC8's browser showing the page from Server1](images/pc8-web-browser.png)

## The interactive demo

**[shafinahmedbd967-art.github.io/Hybrid-Routing-Packet-Tracer](https://shafinahmedbd967-art.github.io/Hybrid-Routing-Packet-Tracer/)**

![The demo page](images/demo-overview.png)

A web page that redraws the network so you can try it without Packet Tracer:

- **Send a packet** between any two devices, or run the four tests above. An envelope travels across the diagram and every router shows which route it used.
- **Routing tables** for all 10 routers, in the same `C / S / R [AD/metric] via` format as Cisco's `show ip route`.
- **The AD test**: turn the static routes off and watch R3, R8, R9 and R10 switch to RIP.
- **The web test**: open Server1's page from PC8.

The demo is built from the project design (roles, addresses and tests above). Its routing tables are worked out from the topology using classful masks, so it models the network rather than reading the `.pkt` file. It is plain HTML, CSS and JavaScript in [`docs/index.html`](docs/index.html), with no libraries.

## Open the project in Packet Tracer

1. Install **Cisco Packet Tracer** (free with a Cisco Networking Academy account).
2. Download [`packet-tracer/Hybrid_Routing_Project08.pkt`](packet-tracer/Hybrid_Routing_Project08.pkt) and open it.
3. Click any router → **CLI**, then try:
   ```
   enable
   show ip route
   show ip protocols
   ```
4. Switch to **Simulation** mode (bottom right) to replay the saved pings, or add your own with the envelope tool.
5. To repeat the AD test on R3 or R10, remove a static route in configuration mode with `no ip route <network> <mask> <next-hop>`, then run `show ip route` again: the network comes back as an `R` route.
6. To try the web test, open **PC8 → Desktop → Web Browser** and go to `http://110.0.0.10`.

## Problems I ran into

| Problem | What fixed it |
|---|---|
| Wrong IP addresses on some interfaces at first | Rechecked every interface against the addressing plan |
| RIP summarised networks automatically and routes went missing | Turned it off with `no auto-summary` |
| PCs could not leave their LAN | Corrected their default gateways |
| Static routes could create routing loops | Planned each next hop carefully before adding it |
| Static and RIP routes needed balancing | Kept static routes only on the edge routers |
| The web page did not load | Fixed the HTTP service settings on Server1 |

## What could be added next

- **OSPF** instead of RIP, which handles larger networks better
- **VLANs** to split each LAN further
- **DHCP** so PCs get their addresses automatically
- **ACLs** to control which networks can reach the servers
- **HSRP or VRRP** for a backup gateway if a router fails

## Repository layout

```
Hybrid-Routing-Packet-Tracer/
├── packet-tracer/
│   └── Hybrid_Routing_Project08.pkt   the Packet Tracer project
├── docs/                              the interactive demo (GitHub Pages)
│   ├── index.html
│   └── fonts/
├── images/                            pictures used in this README
└── README.md
```

## About

| | |
|---|---|
| Course | CSE322 Computer Networks Lab |
| University | Daffodil International University, Department of CSE |
| Semester | Summer 2025 |
| Course teacher | Iffat Mehrin Disha, Lecturer, Department of CSE |
| Made by | **Shafin Ahmed**, section 65-A1, individual project |

[GitHub](https://github.com/shafinahmedbd967-art) · [LinkedIn](https://www.linkedin.com/in/shafin-ahmed-cse2305184/)

The demo uses the Space Grotesk and IBM Plex Mono fonts under the SIL Open Font License (licence files are in `docs/fonts/`).
