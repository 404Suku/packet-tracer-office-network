# Three-Floor Office Network – Cisco Packet Tracer

A secure network for a three-floor office building, designed and built in Cisco Packet Tracer. It covers VLAN segmentation, inter-VLAN routing, DHCP and static addressing, IP telephony, centrally managed wireless, and an ASA firewall with NAT at the internet edge.

![Full topology](screenshots/01-topology-full.png)

| Core and edge | Floors |
|---|---|
| ![Core](screenshots/01a-topology-core.png) | ![Floors](screenshots/01b-topology-floors.png) |

---

## What's in the network

| Area | Devices |
|---|---|
| Internet / Edge | ISP router (2911), ISP-WEB server |
| Firewall | Cisco ASA 5506-X |
| Core / Server Room | R-CORE router (2811), SW-CORE switch (2960), WLC, SRV-INTERNAL server |
| Floors 1–3 | One 2960 switch per floor, 2 PCs, 1 IP phone (7960), 1 lightweight AP and 1 wireless laptop |

### Technologies used
- **VLANs and 802.1Q trunking** to separate departments, voice, wireless, servers and management
- **Router-on-a-stick** for inter-VLAN routing
- **DHCP** pools on the router for every client VLAN, with **static** addressing for servers and network devices
- **Cisco CME (telephony-service)** with a dedicated voice VLAN for the IP phones
- **Wireless LAN Controller** with lightweight APs, WPA2-PSK
- **Cisco ASA firewall** with security levels, dynamic PAT (NAT), stateful inspection and an inbound deny ACL
- **DNS** on the internal server
- Basic hardening: unused switch ports shut down

---

## Addressing plan

| VLAN | Name | Subnet | Gateway | Addressing |
|---|---|---|---|---|
| 10 | FLOOR1-ADMIN | 192.168.10.0/24 | .1 | DHCP |
| 20 | FLOOR2-SALES | 192.168.20.0/24 | .1 | DHCP |
| 30 | FLOOR3-IT | 192.168.30.0/24 | .1 | DHCP |
| 40 | VOICE | 192.168.40.0/24 | .1 | DHCP (option 150) |
| 50 | WIRELESS | 192.168.50.0/24 | .1 | DHCP |
| 60 | SERVERS | 192.168.60.0/24 | .1 | Static |
| 99 | MANAGEMENT | 192.168.99.0/24 | .1 | Static (switches, WLC) / DHCP (APs) |
| – | R-CORE ↔ ASA | 10.0.0.0/30 | – | ASA .1, R-CORE .2 |
| – | ASA ↔ ISP | 203.0.113.0/30 | – | ISP .1, ASA .2 |
| – | ISP ↔ ISP-WEB | 198.51.100.0/24 | – | ISP .1, ISP-WEB .10 |

**Static devices:** SW-CORE 192.168.99.2, SW-F1 .3, SW-F2 .4, SW-F3 .5, WLC 192.168.99.10, SRV-INTERNAL 192.168.60.10

---

## Build walkthrough

### 1. VLANs and trunks
All seven VLANs were created on every switch. PC ports were placed in their floor's VLAN, phone ports use a data VLAN plus voice VLAN 40, and AP ports sit in management VLAN 99. Uplinks to SW-CORE and the router are 802.1Q trunks, and every unused port is shut down.

![SW-CORE VLANs](screenshots/02-sw-core-show-vlan-brief.png)
![SW-F1 VLANs](screenshots/03-sw-f1-show-vlan-brief.png)
![Trunks](screenshots/04-sw-core-show-interfaces-trunk.png)

### 2. Inter-VLAN routing
R-CORE uses one subinterface per VLAN (router-on-a-stick), and each subinterface acts as that VLAN's default gateway.

![R-CORE interfaces](screenshots/05-r-core-show-ip-int-brief.png)
![Floor 1 to Floor 3 ping](screenshots/06-ping-floor1-to-floor3.png)

### 3. DHCP and static addressing
R-CORE hands out addresses for the data, voice, wireless and management VLANs. The first addresses in each subnet are excluded for gateways and static devices.

![DHCP bindings](screenshots/07-r-core-show-ip-dhcp-binding.png)
![PC DHCP address](screenshots/08-f1-pc1-dhcp-address.png)
![Server static IP](screenshots/09-srv-internal-static-ip.png)

### 4. IP telephony
R-CORE runs CME (`telephony-service`). Phones get an address from the VOICE pool, where DHCP option 150 points them at the call manager, then register and receive extensions 1001–1003.

![Telephony config](screenshots/10-r-core-telephony-service.png)
![Registered phones](screenshots/11-r-core-show-ephone.png)
![Test call](screenshots/12-phone-call-f1-to-f2.png)

### 5. Wireless
The WLC manages three lightweight APs (one per floor) broadcasting `OFFICE-WIFI` with WPA2-PSK (AES). Wireless clients land in VLAN 50.

![WLAN config](screenshots/13-wlc-wlan-config.png)
![APs joined](screenshots/14-wlc-access-points-joined.png)
![Laptop connected](screenshots/15-laptop-wifi-connected.png)
![Laptop to server ping](screenshots/16-ping-laptop-to-server.png)

### 6. ASA firewall and internet access
- **Interfaces:** `outside` (security level 0) towards the ISP, `inside` (security level 100) towards R-CORE
- **Routing:** default route to the ISP, plus a summary route back to 192.168.0.0/16 through R-CORE
- **NAT:** dynamic PAT translates every internal network to the ASA's outside address
- **Inspection:** ICMP, HTTP and DNS inspection, so replies to inside traffic are allowed back in
- **ACL:** `OUTSIDE-IN` denies any connection started from the internet

![ASA interfaces](screenshots/17-asa-show-int-ip-brief.png)
![NAT](screenshots/18-asa-show-nat.png)
![ACL hit count](screenshots/19-asa-access-rules.png)
![Inside to internet](screenshots/20-inside-to-internet-success.png)
![Outside to inside blocked](screenshots/21-outside-to-inside-blocked.png)

---

## Testing results

| Test | From | To | Expected | Result |
|---|---|---|---|---|
| Inter-VLAN routing | F1-PC1 (VLAN 10) | F3-PC1 (VLAN 30) | Reachable | ✅ Pass |
| Wireless to server | Laptop (VLAN 50) | SRV-INTERNAL (VLAN 60) | Reachable | ✅ Pass |
| IP phone call | F1-PHONE | F2-PHONE | Call connects | ✅ Pass |
| DNS + web browsing | F1-PC1 / F2-PC1 | `www.isp.com` | Page loads | ✅ Pass |
| Inbound from internet | ISP | SRV-INTERNAL | Blocked | ✅ Blocked (ACL hitcnt = 5) |

---

## Challenges and troubleshooting

**Wireless clients landing in the wrong VLAN:** The laptops first received 192.168.99.x (management) addresses instead of 192.168.50.x. The WLC-PT controller has no VLAN setting on its own interface, so it couldn't tag wireless traffic centrally. I fixed it by switching the WLAN to local switching and configuring the AP switch ports as trunks (native VLAN 99, allowed VLANs 50 and 99). The APs still join the WLC over the management VLAN, and client traffic is tagged into VLAN 50.

**ASA commands not applying:** On the ASA, `exit` from a sub-mode dropped all the way out of configuration mode, so later pasted lines were rejected. I re-entered the config without `exit` lines and verified it with `show running-config`.

**No internet access despite correct config:** Inside PCs could reach the ASA but not the internet, and `show xlate` showed no translations. I checked each hop (R-CORE routing table, ASA routes, ISP interfaces, ISP-WEB addressing), confirmed the ACL was blocking replies by temporarily removing it, and used Packet Tracer's Simulation mode to trace packets layer by layer. Once the inspection policy was in place and the devices were retested, traffic flowed end to end.

**Packet Tracer limitations noted:** The NAT `translate_hits` counters and `show xlate` didn't populate in Packet Tracer even while NAT was working, and some IOS commands (`terminal length 0` on the 2811) aren't supported.

---

## Repository structure

```
├── README.md
├── office-network.pkt        # Packet Tracer file
├── configs/                  # running configs exported from each device
│   ├── R-CORE.txt
│   ├── ASA-FW.txt
│   ├── ISP.txt
│   ├── SW-CORE.txt
│   ├── SW-F1.txt
│   ├── SW-F2.txt
│   └── SW-F3.txt
└── screenshots/
```

## How to open
1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account).
2. Open `office-network.pkt`.
3. Wait about 30–60 seconds for the links, DHCP, phones and APs to come up.