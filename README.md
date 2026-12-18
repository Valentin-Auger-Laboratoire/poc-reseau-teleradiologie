# Network PoC – Secure teleradiology platform

GNS3 lab of a secure multi-site network for a teleradiology company: VLAN segmentation, OSPF routing, VyOS stateful firewall, application DMZ and Extranet zones.

> **Course project (EPISEN engineering school, ITS track), 2025-2026.**

![GNS3 lab overview](images/03-gns3-vue-ensemble.png)

## Contents

- [Context](#context)
- [Trust zones](#trust-zones)
- [Equipment](#equipment)
- [Addressing](#addressing)
- [VLANs and router-on-a-stick](#vlans-and-router-on-a-stick)
- [OSPF routing](#ospf-routing)
- [VyOS firewall](#vyos-firewall)
- [Services](#services)
- [Tests](#tests)
- [5-milestone approach](#5-milestone-approach)
- [Planned for production, not implemented](#planned-for-production-not-implemented)
- [Known limitations](#known-limitations)
- [Repository layout](#repository-layout)

## Context

A teleradiology company (3 sites: Paris, Lyon, Marseille; about 300 employees, around 50 of them mobile) receives medical images from healthcare facilities, makes them available to remote radiologists and sends back the reports. This health data requires:

- **GDPR**: confidentiality, traceability, privacy by design (art. 25, 30, 32, 35);
- **HDS** (French certified health-data hosting): certified hosting, separated environments, access control;
- **DICOM** (TCP 104, or 11112 over TLS) for images, **HL7** (TCP 2575) for clinical data.

The goal of the PoC is to validate a defence-in-depth architecture in GNS3: no low-trust zone reaches a critical zone directly.

![Overall architecture](images/01-architecture-globale.png)

## Trust zones

| Zone | Components | Trust |
|---|---|---|
| Paris / Lyon / Marseille intranets | Site router, core switch, 3 floor switches, 3 PCs (VPCS) | High |
| Firewall zone | VyOS + WAN switch | Medium |
| DMZ | R-DMZ + Debian 12 / Apache2 VM | Controlled |
| HDS Cloud | R-Cloud + PC-Cloud | Controlled |
| Radiologists Extranet | R-Ext-Radio + Debian 12 VM (XFCE, Firefox) | Low |
| Facilities Extranet | R-Ext-Etabli + Debian 12 VM (XFCE, Firefox) | Low |

![Zone legend](images/04-gns3-zones-legende.png)

Every site follows the same model: one core switch connected to three floor switches.

![Typical site](images/02-site-type.png)

## Equipment

| Role | Device |
|---|---|
| Routers (sites, DMZ, Cloud, Extranet) | Cisco c3725, IOS 12.4 (Dynamips) |
| Core and floor switches | Cisco c3660 + NM-16ESW, IOS 12.4 |
| Central firewall | VyOS rolling 2026 (VirtualBox VM) |
| DMZ server | Debian 12 + Apache2 |
| Extranet workstations | Debian 12 + XFCE + Firefox |
| LAN hosts | VPCS (3 per site instead of 50, enough to validate VLANs and routing) |

**Why VyOS?** pfSense was dropped: under GNS3/QEMU it needs HAXM acceleration, which does not work while Hyper-V is enabled. VyOS natively provides a stateful firewall, IPsec and OSPF, and runs in VirtualBox. Integrating it required setting the VirtualBox adapters to "Not attached" and working out the real interface mapping by hand, because VyOS saw ghost interfaces. As long as that mapping was wrong, OSPF would not come up.

![VyOS interface mapping](images/05-mapping-interfaces-vyos.png)

## Addressing

Private RFC 1918 ranges only.

| Network | Range |
|---|---|
| Sites | Paris 172.16.0.0/16, Lyon 172.17.0.0/16, Marseille 172.18.0.0/16, with one /24 per VLAN (172.1x.**VLAN**.0/24, gateway .1) |
| Inter-site WAN links | 10.0.0.0/30 (Paris–Lyon), 10.0.0.4/30 (Lyon–Marseille), 10.0.0.8/30 (Paris–Marseille) |
| WAN switch ↔ VyOS | 10.0.1.0/24 (R-Paris .1, R-Lyon .2, R-Marseille .3, VyOS .254) |
| VyOS ↔ zone routers | 192.168.10.0/30 (Radio), 192.168.20.0/30 (Facilities), 192.168.100.0/30 (DMZ), 192.168.200.0/30 (Cloud) |
| Zones | DMZ 192.168.101.0/24 (server .10), Cloud 192.168.201.0/24, Radio 192.168.11.0/24, Facilities 192.168.21.0/24 |

![Addressing plan](images/06-plan-adressage.png)

## VLANs and router-on-a-stick

| VLAN | Name | Use |
|---|---|---|
| 10 | USERS | Office workstations (exposed zone) |
| 20 | SERVERS | Internal resources |
| 30 | ADMIN | Network devices |
| 40 | IMAGING | MRI, CT scanners (isolation of medical devices) |

Switches are connected by 802.1Q trunks. Inter-VLAN routing uses **router-on-a-stick**: sub-interfaces `fa0/0.10/.20/.30/.40` with `encapsulation dot1Q` on each site router.

![VLANs](images/07-vlan.png)
![802.1Q trunks](images/08-trunks-8021q.png)

## OSPF routing

OSPF area 0 between R-Paris (1.1.1.1), R-Lyon (2.2.2.2), R-Marseille (3.3.3.3) and VyOS (4.4.4.4), over the /30 mesh and the WAN switch. VyOS adds static routes to the sites' /16s and to the zone networks. The zone routers (DMZ, Cloud, Extranet) use static routes towards VyOS.

![Router OSPF neighbours](images/09-ospf-voisins-routeurs.png)
![OSPF and routes on VyOS](images/10-ospf-routes-vyos.png)

## VyOS firewall

Stateful firewall: the `state-policy` accepts return traffic (established/related). Each ingress interface is sent to a named ruleset by a `jump` rule in the forward filter. **Every ruleset ends with a drop (deny by default).**

| Ruleset | Interface | Allowed | Default |
|---|---|---|---|
| **DMZ-IN** | eth4 (DMZ) | TCP 443, TCP 104 (DICOM), ICMP, sources from VyOS / WAN / internal sites | drop |
| **RADIO-IN** | eth3 (Radiologists) | Radio → DMZ, Radio → HDS Cloud, ICMP | drop (no access to 172.x) |
| **ETABLI-IN** | eth5 (Facilities) | Facilities → DMZ only, ICMP | drop |

The full configuration is in [`configs/vyos.conf`](configs/vyos.conf).

![Rulesets](images/11-rulesets-vyos.png)
![show firewall](images/12-show-firewall-vyos.png)

## Services

- **Apache2 in the DMZ** (Debian 12, 192.168.101.10): static "TeleRad Pro" website (login by role, radiologist or facility; dashboard; DICOM file upload form).
- Accessed with Firefox from the Extranet VMs.

![TeleRad Pro login page](images/13-telerad-connexion.png)

## Tests

| # | Test | Source → destination | Result |
|---|---|---|---|
| T01 | Inter-site | Paris PC 172.16.10.10 → Lyon PC 172.17.10.10 | OK, TTL 62 |
| T02 | Inter-site | Paris PC → Marseille PC 172.18.10.10 | OK, TTL 62 |
| T03 | Internal → DMZ | Paris PC → DMZ VM 192.168.101.10 | Reported OK, see [known limitations](#known-limitations) |
| T04 | Radio Extranet → DMZ | Radio VM 192.168.11.10 → DMZ VM | OK, TTL 61 |
| T05 | Radio → internal | Radio VM → Paris PC | Blocked, ICMP 3/13 *administratively prohibited* |
| T06 | Facilities Extranet → DMZ | Facilities VM 192.168.21.10 → DMZ VM | OK |
| T07 | Radiologist web access | Firefox on Radio VM → http://192.168.101.10 | TeleRad Pro page |
| T08 | Facility web access | Firefox on Facilities VM → http://192.168.101.10 | TeleRad Pro page |
| T09 | DICOM upload | Facilities VM, facility role | Simulated in the UI |
| T10 | Radio → 172.x | Radio VM → internal networks | Blocked, ICMP admin. prohibited |

![Test table](images/14-tests-tableau.png)
![Inter-site and DMZ pings](images/15-tests-ping-sites-dmz.png)
![Radio Extranet tests](images/16-tests-extranet-radio.png)
![TeleRad Pro from the Radio VM](images/17-telerad-depuis-vm-radio.png)

## 5-milestone approach

| Milestone | Content |
|---|---|
| 1 – Scoping | Needs analysis, first architecture sketch, market study, business plan with floor prices |
| 2 – Requirements | Regulatory framework (GDPR, HDS, ISO 27001, DICOM, HL7), functional and non-functional requirements, acceptance criteria |
| 3 – Design | Trust zones, exchange scenario, justified choices (VLANs, deny by default, OSPF, DMZ, VPN, HDS Cloud) |
| 4 – Prototype | Complete GNS3 lab: addressing, VLANs, OSPF, VyOS integration, Apache DMZ, Extranet VMs, tests |
| 5 – Wrap-up | Acceptance file, user and deployment guides, maintenance, cost review, vulnerability analysis |

## Planned for production, not implemented

- site-to-site **IPsec** VPN (AES-256) between the 3 sites;
- **client VPN** (IKEv2) for the ~50 mobile radiologists, with **2FA**;
- **HTTPS** (TLS) on the web platform;
- **DICOM TLS** (port 11112);
- **VRRP** for gateway redundancy;
- **IDS/IPS** on DICOM flows (plus Zabbix monitoring);
- device hardening: `enable secret`, SSH, line passwords, BPDU guard, native VLAN other than 1. The PoC's Cisco configs have no passwords.

## Known limitations

- **T03**: the ping replies to 192.168.101.10 come from `*172.16.10.1` with a TTL of 255. In VPCS, the asterisk means the reply comes from the gateway, not from the target: the DMZ VM was therefore probably **not** reached, even though the test was marked as passed.
- **Lyon–Marseille OSPF**: on R-Marseille, neighbour 2.2.2.2 over the direct link 10.0.0.5 stays in `INIT` state. The adjacency on that link is not established (traffic goes through the WAN switch).
- **Rule 40 / DMZ-OUT**: the original configuration had a forward-filter rule 40 (`inbound-interface eth4` → `DMZ-OUT`) duplicating rule 10, so it was never reached, and the DMZ-OUT ruleset was not defined. It is removed and commented in `vyos.conf`.
- **RADIO-IN and ICMP**: RADIO-IN rule 30 accepts all ICMP. The ICMP 3/13 block seen in tests T05/T10 therefore cannot be explained by the transcribed configuration alone: the VM's real config probably differed from the appendix.
- **HTTP-only PoC**: no encryption of exchanges in the lab.
- **Simulated DICOM upload**: the site is static (HTML/CSS), with no backend or real file storage.
- The VyOS configuration is transcribed from the report, not exported from the VM.

## Repository layout

```
configs/   19 Cisco IOS configurations (startup-config) + vyos.conf
gns3/      GNS3 project file (topology only)
images/    diagrams and screenshots from the reports
```

Mapping to the GNS3 node names: `SW-Core-<site>` = S-Paris / S-Lyon / S-Marseille, `SW-Floor<n>-<site>` = S-P*n* / S-L*n* / S-M*n*.

The `.gns3` file only contains the topology. The IOS images (licensed) and the VirtualBox VMs (VyOS, Debian DMZ, Debian Radio, Debian Facilities) are not included.
