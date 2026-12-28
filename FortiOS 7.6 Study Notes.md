# 01 System and Network Settings

## 1.1 Why FortiGate (the big picture)

- **Old model:** secure the perimeter, trust everything inside → no longer valid.
  - Malware enters via infected USB sticks, compromised devices, BYOD, IoT/OT.
  - Attacks can originate **inside** the network → you cannot implicitly trust internal users/devices.

- Modern networks are complex: LAN ↔ internet (vertical), physical ↔ virtual ↔ cloud (horizontal), mobile workforce, partners, customers.

- FortiGate roles/deployments:
  - **Data-center firewall** – protects servers from inbound requests without adding latency.
  - **ISFW (Internal Segmentation Firewall)** – contains a breach inside the network.
  - Also: **DNS server, DHCP server**, web filter, antivirus, IPS (UTM/NGFW).

## 1.2 FortiGate architecture advantages

1. **Consolidation (UTM)** – one device instead of 10 dedicated boxes (no duplicated policies/logging/routing; better for SMB/branches).
2. **Carrier-grade hardware with ASICs** (Fortinet-designed chips):
   - **CP (Content Processor)** – cryptography, pattern matching, SSL/TLS, IPsec.
   - **NP (Network Processor)** – fast packet forwarding / session offload.
   - CP + NP together = **SPU (Security Processing Units)**.
   - Exception: **VMs** (VMware, Xen, Hyper-V, VirtualBox) use generic vCPUs only (no ASIC offload) – but give distributed/cloud benefits.
3. **Flexible** – enable/disable UTM/NGFW features **per firewall policy**; no extra cost for VPN seat licenses.
4. **Cooperative** – open standards (less vendor lock-in); integrates with FortiSandbox, FortiWeb, etc. → **Security Fabric**.

## 1.3 Factory defaults & initial access

- Default operation mode: **NAT mode**.

- Connect to:
  - **port1 / internal switch ports** (entry-level models – usually have a **DHCP server** enabled there).
  - **MGMT interface** (mid-range/high-end).

- GUI default URL: **`https://192.168.1.99`**

- Default login: user **`admin`**, **blank password** (public knowledge) → at first login you are **forced to change it**, then prompted for hostname, dashboard setup, FortiCare registration, etc.

- **Console port / USB management port** → CLI access **without a network** (PuTTY, Tera Term). GUI also has a **CLI Console** widget.

## 1.4 Operation modes
| | **NAT mode** (default) | **Transparent mode** |
|---|---|---|
| OSI layer | Layer 3 (router) | Layer 2 (switch/bridge) |
| Interface IPs | Each interface has an IP | Interfaces have **no IPs** |
| Egress decision | Destination **IP** + routing table | Destination **MAC** address |
| Management | Any interface IP | One **management IP** |

- The course covers **NAT mode only**.

## 1.5 Interface addressing & roles

- In NAT mode, every traffic-handling interface needs an IP (used to source/reply to sessions and as a destination).

- Addressing methods: **Manual**, **DHCP**, **PPPoE** (PPPoE available on CLI).

- **Interface roles:** `LAN`, `WAN`, `DMZ`, `Undefined`
  - Role **hides irrelevant settings on the GUI** (CLI always shows everything) → prevents misconfig.
  - Example: role **WAN** → no DHCP server option, no device detection, **no PING** in admin access (reduces ICMP DoS risk).
  - Need a hidden option? Set role to **Undefined** → shows all options.

- **Aliases** – e.g., rename `port3` display to `internal_network` → policy list easier to read.

## 1.6 Built-in DHCP server

- Set interface to **Manual** IP → enable **DHCP Server**.

- Features:
  - DHCP options (DNS servers, NTP, etc.).
  - **DHCP relay** – forward requests to an external DHCP server (multi-subnet environments).
  - **IP address assignment rules** – map MAC → specific IP (reservations) or allocate ranges (avoid conflicts).

## 1.7 Default gateway / default route

- DHCP or PPPoE → gateway learned automatically.

- Manual IP → **you must create a static default route**: `0.0.0.0/0` → WAN interface → next-hop router IP.

- Without it: no replies to non-connected subnets, **no FortiGuard connectivity** (updates fail), traffic routed wrongly.

- Routing must be configured **before** firewall policies.

## 1.8 Administration methods

- GUI, CLI, **REST API**, **FortiManager**.

- GUI-only: **reports** (can't view on CLI). CLI-only: most advanced settings & **diagnostic commands**.

- CLI access: GUI CLI Console (JavaScript widget), SSH, console port.

- **SNMP** (and similar) = **read-only** monitoring → cannot be used for setup.

## 1.9 Administrator profiles (RBAC)

- Each area: **Read-Write / Read / None**.

- **`super_admin`** profile – used by `admin`, **cannot be changed**, full access (like root).

- Best practice = **least privilege** – e.g., create `auditor_access` (read-only). If the account is compromised, damage is limited.

- Profiles can limit scope: e.g., one admin views only VPN settings; another creates firewall policies & security profiles.

- **Override Idle Timeout** – per-profile override of the global `admintimeout` (under `config system accprofile`) → e.g., long timeout for a NOC monitoring profile without changing it globally.

## 1.10 Trusted hosts

- Per admin account: define source IPs/subnets allowed to log in.
  - Example: trusted host `10.0.1.10` only → login from any other IP gets **authentication failure**.

- If **all** admins have trusted hosts and the source IP is in **none** of them → the **login page is not shown at all**.

- `0.0.0.0/0` = any source (**default**) → change it.

- ⚠️ Beware NAT between the admin PC and FortiGate (source gets translated → trusted host check fails).

- Special admin type: **restricted to provisioning guest accounts** (needs a guest user group).

## 1.11 Global admin settings

- Custom ports for HTTP/HTTPS/SSH/Telnet.

- **Concurrent sessions** – allow/disallow (disallow avoids two sessions overwriting each other's changes).

- Use secure protocols only; enforce **password policy** (complexity, expiry).

- **Idle timeout default = 5 minutes** (shorter = more secure); override per profile.

## 1.12 Administrative access per interface

- Enabled **per interface**: `HTTPS`, `HTTP` (**hidden on GUI by default**), `PING`, `SSH`, `SNMP`, plus:
  - **Security Fabric Connection** = **CAPWAP** (FortiAP, FortiSwitch, FortiExtender) + **FortiTelemetry** (FortiClient & Security Fabric).
  - **FMG-Access** – FortiManager communication.
  - **RADIUS Accounting** – listen for RADIUS accounting (RSSO).
  - **FTM** – FortiToken Mobile push.

- Best practices: only enable on the management interface; disable PING on internet-facing interfaces (DoS); disable unencrypted protocols (HTTP, Telnet).

- IPv4 and IPv6 admin access are **separate** (can reply to ping on IPv6 only).

- With **LAN/WAN roles** set, FortiGate uses **LLDP** to detect an **upstream FortiGate** → prompts to join the Security Fabric.

## 1.13 FortiGuard subscription services

- FortiGuard = up-to-date threat intelligence via the **FDN (FortiGuard Distribution Network)**.

| | **Packages** (downloads) | **Queries** (real-time lookups) |
|---|---|---|
| Services | Antivirus, IPS, app control, etc. | Web filtering, antispam, DNS filter |
| Transport | **TCP** (reliable) | **UDP or HTTPS** (speed, not fault tolerance) |
| Frequency | ~once a day | Every lookup |
| Internet loss | Keeps working with last DB | **Fails** – needs reliable connection |

- Why queries? The web/spam DB is too large and changes too often to download.

- Server location: **Anywhere** (default, load-based worldwide) or **USA only**.

- FortiGuard DNS uses **DNS over TLS (DoT)** by default.

- Check status: GUI **System > FortiGuard** (license status, DB versions) · CLI: `diagnose autoupdate versions` (versions, contract expiry, last update time/result).

## 1.14 Packet flow

- First packets of a session: ingress → checks (DoS, IP integrity, etc.) → routing → policy lookup → session creation → inspection → NAT → egress.

- **NP** can offload established sessions/IPsec; **CP** offloads pattern matching, SSL/TLS, IPsec crypto. (See [[#14.6 Packet flow & offloading]].)

---

# 02 Logging and Monitoring

## 2.1 Log workflow

- Traffic scanned → action per policy → **log message** → log file → stored **locally** or **externally** (FortiAnalyzer, etc.).

- Uses: monitoring, troubleshooting, baselining, compliance (some orgs have **legal logging requirements**).

- **Accurate time is critical** → use **NTP** (recommended).

## 2.2 Log types & subtypes

1. **Traffic logs**
   - **Forward** – traffic accepted/denied by firewall policies.
   - **Local** – traffic to/from FortiGate itself (GUI access, FortiGuard queries).
   - **Sniffer** – one-arm sniffer traffic.
   
1. **Event logs** (system & admin activity): **System** (FortiGuard updates, GUI logins), **User** (firewall-auth login/logoff), **Router**, **VPN** (IPsec/SSL VPN), **WAD**, **Wireless**, **HA**, **Endpoint control**.

2. **Security logs** (`type=utm`): antivirus, web filter, application control, IPS, DLP, email filter (antispam), anomaly (DoS policy), WAF.
   - ⚠️ Security log menus appear on GUI **only if such logs exist**.

## 2.3 Log severity levels (high → low)

1. Emergency 2. Alert 3. Critical 4. Error 5. Warning 6. Notification 7. Information 8. Debug

- **Debug** – only with Fortinet Support.

- Lowest you'd normally use: **Information** (high volume → can wear out disks); often **Notification+** is enough.

## 2.4 Log message structure

- **Header** (common): date, time, `logid`, `type`, `subtype`, `level`, `vd` (VDOM).

- **Body** (depends on type/subtype).
> [!example] Web filter log
> `type=utm subtype=webfilter level=warning policyid=1 srcip=10.0.1.10 dstip=… hostname=… action=blocked msg="URL belongs to a denied category in policy"`
> - `policyid` = matching rule · `action` = what FortiGate did · `msg` = why.

- Knowing log structure matters for **syslog/SIEM integration** (reference: docs.fortinet.com).

## 2.5 Local (disk) logging

- Mid/high-end models with a hard drive; may be enabled by default.

- Stores all log types incl. traffic logs and **log archives** (large).

- Heavy logging → **performance impact**.

- **WAN optimization** uses the disk → can't also disk-log unless there are **two disks**; otherwise log remotely.

- Must enable **disk logging** for **FortiView historical data** (otherwise real-time only). CLI: `config log disk setting`.

- Default: logs older than **7 days** deleted (configurable).

## 2.6 Remote logging options
| Destination             | Notes                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| **Syslog**              | Central repository for any network device                                                |
| **FortiCloud**          | Hosted, subscription; **free tier = 7 days**, paid = **1 year**; good for small networks |
| **FortiSIEM**           | Correlation, risk management, parse/normalize/index                                      |
| **FortiAnalyzer (FAZ)** | Purpose-built log storage & analysis, high log limits (model dependent)                  |
| **FortiManager**        | Mainly central management; **limited daily log volume**                                  |

- External storage is preferred. Local logging is **not required** to log to FAZ/FMG.

## 2.7 FortiAnalyzer basics

- Workflow: registered devices send logs → FAZ stores/indexes → admin views logs / runs reports (GUI; CLI for admin tasks).

- Storage: logs first stored **raw** (archive – not viewable in FortiView/Log View) → then inserted into **SQL database** (viewable & reportable).

- **Operating modes:**
  - **Analyzer** (default) – central aggregator, analytics, reports, event management.
  - **Collector** – collects & **forwards** logs (original binary) to an analyzer / syslog / CEF server; **no reports, no event management**.
  - Changed in the **System Information** widget.

## 2.8 Registering FortiGate on FortiAnalyzer

- FAZ sees devices as **registered** (authorized to store logs) or **unregistered** (requesting).

- Methods:
  1. **Device-initiated request**: on FortiGate enter FAZ IP + enable logging → Apply → confirm FAZ serial number (if *Verify FortiAnalyzer certificate* enabled) → device appears **unauthorized in root ADOM** on FAZ **Device Manager** → FAZ admin **authorizes** (can rename).
  2. **Add Device wizard** on FAZ – by **serial number** or **pre-shared key**.

- After registration: Device Manager shows log status & storage usage.

## 2.9 Log transmission

- Upload options: **real-time** (default) or **store-and-upload** (disk models; logs stored then uploaded on schedule; **CLI only**).

- Default transport: **UDP 514** (per guide; seen in sniffer output to FAZ `10.0.13.125`).

- **Reliable logging** → **TCP**:
  - Enabled **automatically** if FAZ logging set via GUI.
  - CLI configuration → must enable manually (`config log fortianalyzer setting` → `set reliable enable`).
  - Via **Fabric Connector** → **not** auto-enabled.

- Encryption: with reliable logging, **SSL-encrypted OFTP**; level via `enc-algorithm`.

- FortiCloud logging uses TCP; `enc-algorithm` default **high**.

- FOS & FAZ **7.2+** with reliable logging: **confirm queue** – FortiGate keeps logs until FAZ confirms receipt via **sequence numbers (`seq_no`)**, then clears them.

## 2.10 Log management best practices

- Don't log everything (e.g., disable on isolated test networks, restricted guest networks).

- Prioritize: traffic types, sources/destinations, security events, **unexpected frequency** (more *or* less than normal), off-hours activity.

- FAZ global policies:
  - **Log roll policy** – roll/upload when size threshold exceeded.
  - **Automatic deletion policy** – for logs, quarantine, reports, content archives.
  - ⚠️ All deletion policies are always active → whichever threshold hits first wins (disk utilization policy vs global auto-deletion).

## 2.11 Viewing logs on FortiGate

- **Log & Report** menu (e.g., *Security Events*, *Forward Traffic*).

- Formatted table view (filterable) vs raw view.

- Click a log → **Log Details** pane; archived data (e.g., DLP) shows in *Archived Data*.

- **Log location** selector: Disk / FortiAnalyzer / FortiCloud.

- Filters: `+` icon per column, or **right-click value → quick filter** (e.g., filter all logs with category X).

- Add columns via right-click on column header.

- Policy list → right-click policy → **Show Matching Logs** → Forward Traffic filtered by **policy UUID**.

- CLI:
  ```
  execute log filter ...      # choose device, category, lines (max 1000)
  execute log display
  ```
  - Raw format. ⚠️ If logging only to **syslog/SIEM**, logs can't be viewed on CLI/GUI.

## 2.12 Viewing logs on FortiAnalyzer

- **Log View** – normalized logs, by device, Fabric group, or **log group** (virtual grouping, no DB/disk usage). Can import logs from other FAZ.

- Traffic / Security / Event logs; **summary dashboards** with widgets (dashboard time filter applies to all widgets).

- **Historical** (default; required for custom view & chart builder) vs **Real-time** (can pause).

---

# 03 Firewall Policies and NAT

## 3.1 Firewall policy fundamentals

- **All traffic through FortiGate must match a policy.**

- Policy = rule set: match criteria + action + options (NAT, authentication, security profiles, logging).

- Evaluated **top-down, first match wins**. No match → **implicit deny** (policy ID 0).

- FortiGate is **stateful** → create one policy for the **direction that initiates** the session; replies allowed automatically.

- Every policy/object has a **UUID** (used in logs, FAZ/FMG integration).

## 3.2 Policy types
| Type                     | Purpose                                                     |
| ------------------------ | ----------------------------------------------------------- |
| Firewall policy          | Traffic through FortiGate                                   |
| Virtual wire pair policy | Traffic between interfaces of a virtual wire pair           |
| Multicast policy         | Multicast between interfaces                                |
| **Local-in policy**      | Traffic **to** FortiGate interfaces (restrict admin access) |
| **DoS policy**           | Detect anomalous traffic patterns arriving on an interface  |

- Only **Firewall Policy** visible by default → others appear via **Feature Visibility** / interface config.

## 3.3 Policy name & GUI requirements

- GUI: **Name is mandatory** (best practice). CLI: optional – but editing such a policy in GUI later requires a name.

- **Allow Unnamed Policies** (Feature Visibility) → name optional on GUI.

## 3.4 Match criteria

1. **Incoming interface**
2. **Outgoing interface**
3. **Source**: address object (**mandatory**) + optional **user / user group** + or **Internet Service (ISDB)**
4. **Destination**: address object / ISDB / geography / **VIP**
5. **Schedule** (time-based)
6. **Service** (protocol + port)

- **Show Logic** button → labels *Any of* (OR within a field) / *And any of* (AND between fields).
> [!example] Show Logic
> Source = Windows-Client **or** Mac-Clients, **AND** user = LDAP-Admin/Finance/Sales, **AND** destination = Webserver1 or 2, **AND** service = DNS/HTTP/HTTPS → all must match.

- Actions: **ACCEPT** (then NAT, auth, UTM, etc.) or **DENY** (drop).
> [!example] Allow FTP only to certain servers
> Destination = FTP server addresses, Service = FTP, Source = all, Schedule = always, Action = ACCEPT.

## 3.5 Interfaces in policies

- GUI default: one incoming + one outgoing interface. Enable **Multiple Interface Policies** (Feature Visibility) for multiple/`any`.

- CLI always allows multiple or `any`.

- `any` can't be combined with other interfaces.

## 3.6 Source / destination objects

- **FQDN** objects must resolve via DNS and be cached → configure DNS correctly (otherwise warning & policy may not work).

- **ISDB & geography DB** require valid **FortiCare** support contract.

- **Geographic ISDB objects** – country, region, city for finer ISDB control; referenced by **name** (not ID).

- Source: **either** address **or** ISDB – **not both**.

- **User is optional** – makes policy more specific; leave out to match more traffic.

- **No user field in destination** – users are identified at **ingress**; packets go to egress only after successful auth.

- Geographic addresses – IP ranges per country, updated by FortiGuard.

## 3.7 Security profiles in policies

- Inspect traffic already conditionally accepted (AV, web filter, IPS, app control…).

- Inspection mode: **flow-based** or **proxy-based**.

- Hidden by default (enable in Feature Visibility): **Video Filter, VoIP, Web Application Firewall, Virtual Patching, Inline-CASB**.

## 3.8 Policy IDs & ordering

- Policy ID = identifier, **never changes** when moved.

- **Policy** column = name + ID.

- **Policy Advanced Options** (Feature Visibility) → manually set ID; duplicate ID → error.

- CLI: `edit 0` → assigns **next available ID**.

- List views:
  1. **Interface Pair View** (default) – grouped by in/out interface pair.
  2. **Sequence Grouping View** – single list, custom labels/sections.
  3. **By Sequence** – single list.

- Think of policies as **one ordered list** → **specific first, general last**; heavily used rules near top.
> [!example] Ordering
> `Block_FTP` (ID 2) below `Full_Access` (allow all) never matches → move Block_FTP above Full_Access. IDs stay the same.

- **Move by ID** (before/after a given ID) – useful with hundreds of policies; only in **By Sequence** or **Sequence Grouping View**; *Jump to policy after move* enabled by default.

## 3.9 Consolidation & best practices

- Combine similar policies (merge services, pick suitable logging).

- ⚠️ **ALL_ICMP** is not scanned by web filter/AV → applying those profiles to ICMP does nothing.

- ⚠️ Logging set to **Security Events (UTM)** → no traffic logs for traffic without UTM events (e.g., ICMP).

- Changes apply **immediately** → use maintenance windows & test with a few IPs/users first.

- Make policies as specific as possible (correct subnets), use security profiles, configure logging.

## 3.10 Flow vs proxy inspection
| Flow-based | Proxy-based |
|---|---|
| Inspects packets as they pass (real-time) | **Buffers** content and inspects as a whole |
| Lower resource use, higher throughput | More data points → more features (e.g., **usage quotas**, **web profile override**) |
| Recommended where throughput matters | More latency |

- Models with **≤ 2 GB RAM** don't show proxy settings on GUI (and since 7.4.4 don't support proxy features). Check RAM: `diagnose hardware sysinfo conserve`.

## 3.11 Policy logging options

- **Log Allowed Traffic**:
  - **Security Events** (default) – logs only sessions with UTM events.
  - **All Sessions** – log every session.

- **Generate Logs when Session Starts** → log at start + at end (2 logs). CLI: `set logtraffic-start enable`. Not shown on GUI if no internal storage.

- Traffic logs normally created **when session closes**; security (attack) logs created **immediately**.

- Reduce load from denied traffic: `set ses-denied-traffic enable` (denied sessions kept in session table → no policy lookup for every packet) + `block-session-timer` (default **30 s**).

- View: **Log & Report > Forward Traffic**, filter by policy UUID or right-click policy → **Show matching logs**.

## 3.12 NAT concepts

- NAT = translate IP addresses; **PAT** = also translate ports.

- Benefits: hides real addresses (security), saves public IPv4, address flexibility (keep private IPs if ISP changes).

- **SNAT** – translate source → enable **NAT on the firewall policy**.

- **DNAT** – translate destination → configure **VIP** and use as policy destination.

## 3.13 SNAT options in a policy

1. **Use Outgoing Interface Address** (`set nat enable`)
   - Many-to-one → **PAT** (same behavior as overload pool).
   - Source port is translated **only if needed** to avoid a session clash (5-tuple).
   - **Fixed port** → disables port translation → two hosts needing the same source port → only one connection succeeds.
> [!example] PAT
> PC1 `10.0.1.10:2000` and PC2 `10.0.1.11:2000` → both to `80.80.80.80:443` via `70.70.70.70`. PC1 keeps port 2000; PC2 gets translated to e.g. 30000 to avoid a clash.
2. **Use Dynamic IP Pool**

## 3.14 IP pool types
| Type | Behavior |
|---|---|
| **Overload** (default) | Many-to-one/few with PAT |
| **One-to-one** | One internal host ↔ one pool IP, first-come first-served; pool exhausted → **packets dropped** |
| **Fixed port range** | CGN – deterministic port ranges |
| **Port block allocation** | CGN – blocks of ports per host |

- Usually configure pools in the same subnet as the interface IP; otherwise routing must be configured (e.g., interface `172.16.100.1/24` with pool `10.10.10.1-50` fails without routing).
> [!example] Overload: `10.0.1.10` → `70.70.70.71` from pool `70.70.70.71–75`.
> [!example] One-to-one: pool of 2 IPs; PC1 → .71, PC2 → .72, **PC3 dropped**.

## 3.15 Virtual IPs (VIPs) – DNAT

- Default type: **Static NAT** (one-to-one):
  1. Inbound to external IP → DNAT to mapped IP (**any port/protocol**) when policy uses the VIP as destination.
  2. Outbound from mapped IP with NAT enabled → SNAT uses the **VIP external IP** (not egress interface IP) – **only if the VIP is referenced in an enabled inbound policy**; otherwise egress interface IP is used. Can override with IP pool.

- **FQDN VIP** – external/internal addresses as FQDN objects (auto-updates).

- **Port forwarding** → no longer one-to-one; reuse one external IP with different external ports.
> [!example] Port forwarding
> `70.70.70.70:8080 → 192.168.0.70:80` and `70.70.70.70:8081 → 192.168.0.71:80`
> `70.70.70.70:222 → SSH server :22` (port translated)

> [!example] Static NAT
> Internet → `70.70.70.71:443` → DNAT → `172.16.1.10:443` (port unchanged). The interface IP (70.70.70.70) can differ from the VIP external IP if upstream routing/ARP is right. Server's outbound DNS to `4.2.2.2` is SNATed to `70.70.70.71` (no PAT).

## 3.16 VIPs vs address objects – `match-vip`

- VIPs and address objects are stored separately.

- **Since 7.2.4, `match-vip` is enabled by default** → address objects (e.g., `all`) also match VIP traffic.

- Problem: a top **DENY** policy with destination `all` would also block VIP traffic.

- Fix: **disable `match-vip`** on that deny policy → it won't match VIP traffic.

- ⚠️ `match-vip` is only available when action = **DENY**.

## 3.17 ARP reply

- Enabled by default on **VIPs and IP pools** → FortiGate answers ARP for their external IPs.

- Usually not needed if routing is right, but saves you when upstream routing is incomplete → **keep enabled** (best practice).
> [!example] ISP router has `80.80.80.0/24` as directly connected via port1 (no route via 70.70.70.2). It ARPs for `80.80.80.1`; FortiGate replies because ARP reply is enabled → it works.

## 3.18 NAT best practices

- Double-check IP pool start/end; no overlap with interface IPs or hosts on connected networks.

- Internal + external users accessing same servers → split DNS so internal users get the **internal IP**.

- No inbound NAT unless needed (e.g., inbound SMTP NAT could create an **open relay**).

- NAT changes → maintenance window (can cause outages).

---

# 04 Routing

## 4.1 Routing basics

- NAT mode = IP router (IPv4 & IPv6).

- Routes **firewall (user) traffic** and **local-out traffic** (FortiGate-generated: ping, FortiGuard updates).

- Route lookup picks **most specific route** (longest prefix); ties → attributes (distance, metric, priority).

-  **Routing happens before** firewall policy, content inspection, traffic shaping, SNAT → security config must follow routing.

## 4.2 Route lookups per session

- Two lookups: (1) first packet from originator, (2) first reply packet.

- Result stored in **session table** → later packets follow the session, not the routing table.

- Exception: routing table change affecting the session → route info flushed and re-looked up.

## 4.3 RIB vs FIB

- **RIB** (routing table): best active connected, static, dynamic routes. Viewable in GUI & CLI.

- **FIB** (kernel forwarding table): mostly RIB + system entries; **CLI only**. Lookups actually use the FIB.

## 4.4 Route lookup order

1. **Policy routes** (regular) – action *Forward Traffic* (if FIB-valid) or *Stop Policy Routing* (go to normal routing).
2. **ISDB routes**
3. **SD-WAN rules**
4. **FIB** (standard routing)
5. No match → **drop + ICMP destination network unreachable**.

## 4.5 Static routes

- "Packets to this destination → this interface → this gateway", with distance & priority.

- **Default route** `0.0.0.0/0.0.0.0` → at least one on edge FortiGates.

- Not needed for directly connected subnets.

- **Named address destination**: address object of type **Subnet** or **FQDN** with **Routing configuration** enabled.

- **ISDB routes** (e.g., route Netflix via ISP1): configured like static routes but are actually **policy routes** → precedence over the routing table; shown in **policy route table**.

## 4.6 Routing monitor

- Dashboard widget; **Static & Dynamic** view.

- Route types shown: **Static, Connected** (auto when interface has IP), **Dynamic** (BGP, OSPF…).

- **Not shown:**
  - **Inactive** routes (interface down, link monitor detected dead gateway).
  - **Standby** routes (duplicate with higher distance – e.g., backup default route, OSPF route vs lower-distance static).
  - **Policy routes** (policy routes, ISDB routes, SD-WAN rules) → separate *Policy* view.

- Standby/inactive live in the **routing table database**.

- CLI: `get router info routing-table all` (same as GUI) · `get router info routing-table database`.

## 4.7 Route attributes
### Distance (administrative distance)

- **First tiebreaker**; lowest wins → installed; others standby (database).

- Default values:

| Route | Distance |
|---|---|
| Connected | 0 (hardcoded) |
| Static | 10 |
| eBGP | 20 |
| OSPF | 110 |
| IS-IS | 115 (hardcoded) |
| RIP | 120 |
| iBGP | 200 |

- Same distance, different protocols → **last learned wins** (non-deterministic → avoid).
### Metric

- Tiebreaker among routes from the **same dynamic protocol** (RIP = hop count, OSPF = cost from bandwidth). Lowest wins.
### Priority

- For **static routes with same distance** → **all installed**; lowest priority preferred for forwarding. Default **1** (per guide). Lower = better.

- Dynamic routes: only **BGP** priority configurable; others hardcoded.

- Set in static route **Advanced Options**; Priority column hidden in monitor by default.

- CLI output: `[distance/metric]` … for static also `[priority/weight]` (dynamic weight always 0).
> [!example] CLI output
> `S* 0.0.0.0/0 [10/0] via 192.2.0.2, port1, [1/0]` → distance 10, metric 0, priority 1, weight 0.

## 4.8 Route Lookup tool (GUI)

- Partial criteria (e.g., only dest `8.8.8.8` + TCP) → checks **routing table only**.

- **All criteria** (dst, dport, src, sport, protocol, source interface) → checks routing table **and policy routes** (redirects to policy route page if matched).

## 4.9 Reverse Path Forwarding (RPF)

- Anti-spoofing: is there a route back to the source via the incoming interface? Only on the **first packet** of a session.

- Modes:
  1. **Feasible path** (formerly *loose*, **default**) – any active route to source via incoming interface (not necessarily best).
  2. **Strict** – the matching route must also be the **best** route.

- CLI: `config system settings` → `set strict-src-check enable` · Disable per interface: `config system interface` → `set src-check disable`.

## 4.10 ECMP

- Routes with **same destination, distance, metric, priority** → all installed; traffic load-balanced; also failover.

- Algorithms:
  1. **Source IP** (default) – same source → same route.
  2. **Source-destination IP**
  3. **Weighted** (static only) – route or interface weight; higher weight = more sessions.
  4. **Usage (spillover)** – fill first link until spillover threshold, then next.

- SD-WAN disabled: `config system settings` → `set v4-ecmp-mode {source-ip-based | source-dest-ip-based | weight-based | usage-based}`
  - Spillover thresholds on interfaces (default 0 = disabled; lowest-numbered interface first). Weights on route/interface.

- SD-WAN enabled: `v4-ecmp-mode` hidden → `config system sdwan` → `set load-balance-mode` (adds **volume** algorithm; weights/spillover configured on **SD-WAN members**).
  - **Volume**: tracks cumulative bytes per member and distributes per weight.
> [!example] ECMP to `10.0.4.0/24` via port1 & port2: user A → port1, user B → port2. Remove port1 route → both use port2.

---

# 05 Firewall Authentication

## 5.1 Why authenticate

- IP-based rules don't tell you **who** is using a device; user-based policies follow people across devices.

- After validation, FortiGate applies policies/profiles per user/group.

## 5.2 Methods

1. **Local password** – users stored on FortiGate (good for a single FortiGate). *User Definition* wizard → *Local User* (+ optional email/SMS, 2FA, group).
2. **Server-based (remote)** – RADIUS, TACACS+, LDAP, **POP3 (CLI only)**; the **server** validates credentials. Good for multiple FortiGates or existing directories.
3. **Two-factor** – on top of 1 or 2 (something you know + something you have).

- Remote server usage options:
  - **Option 1:** create user on FortiGate pointing to remote server type (username must exist on server) – common when adding 2FA.
  - **Option 2:** add the remote server to a **user group** → any user on that server (or specific server groups, e.g., LDAP groups) can authenticate.

- Users/groups then added to firewall policy **source**.

## 5.3 LDAP (Lightweight Directory Access Protocol)

- Directory protocol; operations: search, compare, add/delete; **bind** = authenticate.

- Tree: `dc` (domain Component) → `ou`  (Organizational Unit)→ `cn` (Common Name- User Group) / `uid`.
  - `abc.com` → `dc=abc,dc=com`; users in `ou=people,dc=abc,dc=com` (that's the **DN** Distinguish Name).

- FortiGate LDAP server settings:
  - **Common Name Identifier** – attribute holding username: AD → **`sAMAccountName`** or `cn`; others `uid`.
  - **Distinguished Name** – where to start searching (base DN).
  - **Bind Type** – Simple / Anonymous / **Regular** (needs a bind account; required for searching across domains).
  - **Secure Connection** – **LDAPS (636)** or **STARTTLS** + CA cert. Plain LDAP **389 = cleartext passwords** → avoid.
  - **Test Connectivity** (connection only) vs **Test User Credentials**.

## 5.4 RADIUS

- AAA protocol, no tree. FortiGate sends **ACCESS-REQUEST**; replies:
  - **ACCESS-ACCEPT** (valid) · **ACCESS-REJECT** (invalid) · **ACCESS-CHALLENGE** (needs 2nd factor/token).

- Settings: primary/backup server IP/FQDN, **shared secret**, auth method (`chap`, `pap`, `mschap`, `mschap2`; **Default** tries **pap → mschap2 → chap**).

- FortiGate must be configured as a **client (NAS)** on the RADIUS server or it won't reply.

- **Include in every User Group** – adds server to all groups → only for special cases.

- Fortinet **VSA dictionary** extends RADIUS attributes.

## 5.5 Testing
```
diagnose test authserver ldap <server_name> <user> <password>
diagnose test authserver radius <server_name> <scheme> <user> <password>
```

- Reports success/failure + **group membership**. Always test before using in policies.

## 5.6 Two-factor authentication (OTP)

- OTPs: time-based, short-lived, single use.

- Delivery: **FortiToken 200** (hardware), **FortiToken Mobile** (software), **email**, **SMS** (user needs contact info).

- New code every **60 s** (default). **NTP strongly recommended** (clock sync).

- **FortiToken Mobile Push** – approve in app, no code typing.

- Algorithm: **seed** (random, fixed) + **time** → OTP. FortiGate regenerates the same code and compares.

- Registering tokens (*FortiTokens* page):
  - Hardware: **serial number** (or import text file, one per line).
  - Mobile: **activation code**; **2 free FortiToken Mobile** licenses per FortiGate.
  - A token can be registered to only **one FortiGate** → for many FortiGates use **FortiAuthenticator** as central validation server.

- Assign: edit user → *Enable Two-factor Authentication* → choose token.

- ⚠️ 2FA **not supported with explicit proxies**.

## 5.7 Active vs passive authentication

- **Active** – user prompted (local, server-based, 2FA).

- **Passive** – identity learned transparently (SSO): **FSSO, RSSO, NTLM**.

## 5.8 Authentication in policies

- Add user/group to policy source. Objects can be local, remote server, PKI, FSSO users.

- Active auth needs a supported protocol to prompt: **HTTP, HTTPS, FTP, Telnet**.

- **DNS must be allowed** (and defined in the policy) before authentication → name resolution; DNS also passes if auth fails (so the user can retry). `HTTP` service alone (TCP 80) doesn't include DNS (UDP 53); `ALL` does.
> [!example] Policy matching with auth (active only)
> - ID 17: LOCAL_SUBNET + Guest-group → no match yet (not authenticated) → skip
> - ID 18: LOCAL_SUBNET + other group → skip
> - ID 19: LOCAL_SUBNET, no auth → **matches → no prompt**
> - If **all** candidate policies require auth → user gets login prompt.
> - With **passive** auth that identifies the user as Guest-group → matches 17.
> - Active + passive together: passive identified users are never prompted; active = **backup**.

## 5.9 Changing prompt behavior

- Fall-through policy without auth → users never prompted (default).

- Options: enable auth on all policies, or CLI `auth-on-demand`:
  - **implicit** (default) – no prompt if a fall-through policy exists.
  - **always** – prompt for any active-auth policy; traffic blocked until authenticated.

- **Captive portal on the interface** → everyone on that interface must authenticate.

## 5.10 Authentication timeout

- Protects against IP reuse & memory exhaustion.
1. **Idle** – no packets from host for X time → logout.
2. **Hard** – absolute time from login.
3. **New session** – logout if no **new** sessions created within X (even if old sessions active).

- Monitor: **Dashboard > Assets & Identities > Firewall Users** (user, group, duration, IP, traffic, method); can **deauthenticate** one/many. Admins not shown (they log into FortiGate, not through policies).

---

# 06 Fortinet Single Sign-On (FSSO)

## 6.1 Concept

- **SSO**: log in once, access all resources. **FSSO**: FortiGate identifies users (username, IP, groups) **without prompting**, learned from directory login events.

- FortiGate keeps a local DB of user ↔ IP ↔ group; **DC authenticates**, FortiGate doesn't.

- Used with **Windows AD**, **Novell eDirectory**, Citrix/terminal services.

## 6.2 Deployment modes

1. **DC agent mode** (**recommended**, most scalable)
2. **Collector agent-based polling mode**
3. **Agentless polling mode** (FortiGate polls DCs itself – small networks)

- Others: **TS agent** (Citrix/terminal servers; needs collector agent or FortiAuthenticator), **eDirectory agent** (Novell API or LDAP).

## 6.3 DC agent mode

- **DC agent on every DC** + **collector agent** on a domain member Windows server.

- Flow:
  1. User logs into DC.
  2. DC agent sees login event → sends to collector (**UDP 8002**).
  3. Collector resolves workstation name via DNS, checks groups → sends to FortiGate (**TCP 8000**) – user, host, IP, groups.
  4. FortiGate matches traffic source IP to logged-in users → no prompt.

- Collector: group verification, workstation checks, FortiGate updates; can send domain local, OU, global security groups.

- Double DNS resolution issue fix (registry on DC): `HKLM\Software\Fortinet\FSAE\dcagent` → `donot_resolve = (DWORD) 1`.

## 6.4 Collector agent-based polling mode

- Collector only (no DC agents); polls each DC every few seconds → more resources, more traffic.

- **WinSecLog** polling uses **SMB TCP 445**.

- Polling methods (most → least recommended):
  1. **WMI** – collector is WMI client; DC returns requested login events; less network load.
  2. **WinSecLog** – reads all security event logs; doesn't miss events; may be slow on big networks; requires auditing of specific event IDs.
  3. **NetAPI** – `NetSessionEnum`; fastest, but **can miss logins** under DC heavy load.

## 6.5 Agentless polling mode

- FortiGate polls DCs directly via **SMB (445)**; event IDs **4768 & 4769** only.

- More FortiGate resources, poor scalability, no extra collector features (e.g., workstation checks).

- Needs **LDAP server** configured for group info.

## 6.6 DC agent vs polling summary
|                    | DC agent mode                   | Polling mode                                         |
| ------------------ | ------------------------------- | ---------------------------------------------------- |
| Install            | DC agent on each DC + collector | Collector only (or none)                             |
| Scalability        | Higher                          | Lower (queries every DC; redundancy doubles queries) |
| Missed events      | Rare                            | Possible (depends on method)                         |
| Collector location | Any domain Windows host         | Any domain Windows host                              |

## 6.7 AD network requirements

- **Own DNS server** – login events contain workstation **name**, not IP; DNS must update promptly on IP changes.

- Collector connectivity to **workstations** (logoff isn't logged → workstation verification via WMI/remote registry).

## 6.8 FortiGate configuration

- **Security Fabric > External Connectors**:
  - **Poll Active Directory Server** (agentless): DC IPs + AD admin credentials + LDAP server.
  - **Fortinet Single-Sign-On Agent**: collector IP(s) + password; user group source:
    - **Collector Agent** – filters created on the collector.
    - **Local** – filters created on FortiGate via LDAP; ⚠️ collector must be in **Advanced** mode.

- Agents downloaded from Fortinet Support: DC agent, `FSSO_Setup` (MS collector), `FSSO_Setup_edirectory`, `TSAgent_Setup`; `.exe` and `.msi`.

- Version: collector needn't match FortiGate firmware exactly (use latest for your major release) but **DC agent version must match collector version**.

## 6.9 Installation steps

- **Collector:** run as admin → accept license → install path (default **FSAE**) → service account `Domain\User` → choose monitoring/NTLM/directory access (**install in Advanced mode** best practice) → *Launch DC Agent Install Wizard*.

- **DC agent wizard:** collector IP & port → domains to monitor (missing = trust/permissions issue) → users to ignore → choose DCs (at least one; **DC reboot required**) → select **DC Agent Mode** (Polling = no DC agent) → reboot.

## 6.10 Collector agent settings

- Listening ports (UDP for DC agents, TCP for FortiGate), NTLM, SSL, password with FortiGate, timers.

- **Group filters** – which groups are sent to which FortiGate; **default filter** for FortiGates without a specific one. Limits: low-end **256 AD groups** (per VDOM).
  - Changing Standard ↔ Advanced → **recreate filters**.

- **Ignore User List** – service accounts (AV, backups) that would overwrite real user logins. Add manually, *Add Users*, or *Add by OU* (all users in OU).

- **Timers:**
  - **Workstation verify interval** – checks via ports 139/445 & remote registry whether user still logged in; failure → *not verified*. (Set Remote Registry service to auto-start.)
  - **Dead entry timeout** – ages out *not verified* entries (FortiGate treats OK & not verified alike).
  - **IP address change verify interval** – detects DHCP IP changes.
  - **Cache user group lookup result** – caches membership (not updated on AD change until expiry).

- **AD access mode:**

| Standard | Advanced |
|---|---|
| NetBIOS `Domain\Group` | LDAP `CN=User,OU=…,DC=…` |
| Groups only in policies | Users, groups, **OUs**; **nested groups** |
| Filters on collector | Filters on collector or FortiGate |

- Recommendation: create filters on the **collector** (if collector LDAP fails, FSSO fails regardless).

- Supported group types: security groups, universal groups, groups in OUs, local/universal groups containing universal groups from child domains (Global Catalog only).

- **`SSO_Guest_Users`** – passive-only setups: users not in any FSSO group land here (give limited access). ⚠️ Can't be used when active auth also enabled.

- Advanced: **TS agent** (multiple users share one IP → reports user + IP + **port range**; must go via collector; not with FortiGate polling), **RADIUS accounting** & **syslog** sources, **Event IDs to poll**.

## 6.11 Troubleshooting FSSO

- Required ports: **139, 445** (workstation verification / polling), **389** (LDAP), **636** (LDAPS), plus 8000/8002.

- Guarantee **≥ 64 Kbps** per DC (traffic shaping).

- Flush inactive sessions; DNS must be correct.

- ⚠️ **Never set workstation verify interval to 0** (stale entries never deleted).

- Passive-only: give `SSO_Guest_Users` a policy; with active backup don't use it.

- FortiGate log level **Notification** minimum (Information/Debug for more).

- Collector logging: levels **Debug / Information (recommended for troubleshooting) / Warning (default) / Error**; file size default **10 MB**; *Log login events in separate logs* → *View login Events*.

- CLI:
```
diagnose debug authd fsso list            # logged-in FSSO users (user, group, IP, workstation, MemberOf)
diagnose debug authd fsso server-status   # FortiGate ↔ collector connection
diagnose debug authd fsso clear-logons / filter / refresh-logons / refresh-groups
execute fsso refresh                      # refresh group info
diagnose debug fsso-polling detail        # agentless: per-DC stats ("read log offset" should increase)
diagnose debug fsso-polling refresh-user  # flush active FSSO users
diagnose debug application fssod -1       # agentless real-time debug (fssod daemon)
```

- Agentless: sniff port **445**. Offset increasing but no logins → check group filter & DC event IDs.

---

# 07 Certificate Operations

## 7.1 Digital certificates

- File signed by a **CA** (Certificate Authority) binding an identity (person, device like `webserver.acme.com`, or thing like a CRL -> Certificate Revocation List ) to a public key (PKI). Standard: **X.509v3**.

- Purposes: **Authentication** (CN -> Common Name/ SAN -> Subject Alternative Name), **Encryption/decryption** (key pairs), **Integrity**.

- Key fields: **Subject** (DN -> Distinguish Name, CN), **SAN**  (alternate IDs: DNS name, email), **Issuer**, **Valid From/To**, **Subject Key Identifier / Authority Key Identifier** (chain relationship).

- FortiGate uses certificates for: **inspection** (inbound/outbound SSL), **privacy** (secure connections to FortiGuard, browsers), **authentication** (users, VPN, admin 2nd factor).

## 7.2 How FortiGate validates a certificate

1. **CRL** check (serial on revocation list → untrusted).
2. **Issuer** – has the CA cert?
3. **Validity dates**.
4. **Signature** verification.

- Signature process: CA hashes cert → signs hash with **private key**. FortiGate hashes cert with same algorithm → verifies signature with **CA public key** → compares hashes (match = integrity). Correct terms: **sign/verify** (not encrypt/decrypt).

## 7.3 Why inspect SSL

- Encrypted traffic can hide malware/C&C (e.g., infected HTTPS site with valid cert passes uninspected).

## 7.4 SSL inspection modes
| **Certificate inspection**                                                                                              | **Full SSL (deep) inspection**                             |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| No decryption                                                                                                           | FortiGate **proxies** (2 sessions: client↔FGT, FGT↔server) |
| Reads **SNI** -> Server Name Indication in Client Hello → validated vs CN/SAN; no SNI → uses Subject/SAN of server cert | Decrypts, inspects, re-encrypts with its own keys          |
| Only **web filtering & application control**                                                                            | All profiles (AV, IPS, DLP…)                               |
| Stops HTTPS bypass of blocked sites                                                                                     | Protects HTTPS, SMTPS, POP3S, IMAPS, FTPS…                 |

## 7.5 SSL/SSH inspection profiles

- Predefined: **no-inspection** (default on new policies), **certificate-inspection** & **deep-inspection** (read-only), **custom-deep-inspection** (editable).

- Custom profile modes: **Multiple Clients Connecting to Multiple Servers** (outbound) or **Protecting SSL Server** (inbound).

- Re-encryption CA default: **`Fortinet_CA_SSL`**.

- **Exemptions** (needed for HSTS sites, legal privacy e.g., banking):
  - By web category – default exempt: **Finance and Banking, Health and Wellness**.
  - By address – e.g., `google-play`, `skype`, `verisign` (FQDN).
  - **Reputable websites** – FortiGuard-maintained allowlist.

- **Invalid certificates** (expired, revoked, validation timeout, validation failed) → actions: **Keep Untrusted & Allow**, **Block**, **Trust & Allow**.

- Two checks in parallel: invalid reasons + **chain validation** vs local CA store.

- Presented cert: trusted → signed by `Fortinet_CA_SSL`; untrusted → signed by `Fortinet_CA_Untrusted`. **Log SSL anomalies** option.

- **Untrusted SSL certificates** setting:
  - **Allow** – temp cert signed by `Fortinet_CA_Untrusted` → browser warns.
  - **Block** – connection blocked.
  - **Ignore** – always sign with `Fortinet_CA_SSL` (browser won't warn even for bad certs).

- ⚠️ Import **`Fortinet_CA_SSL`** into clients' trusted root store; **never** import `Fortinet_CA_Untrusted`.

## 7.6 CA certificate requirements for deep inspection

- FortiGate generates a key pair + cert per new flow on the fly.

- CA cert must have **`cA=True`** and **`keyUsage=keyCertSign`** (RFC 5280 §4.2.1.9).

- Options: built-in self-signed `Fortinet_CA_SSL`, or a **subordinate CA** cert issued by company CA (clients already trust root). Install full chain on FortiGate; FortiGate sends chain → only root needed on clients.

## 7.7 Protecting an SSL server (inbound)

- Select **Protecting SSL Server**, import server **cert + private key** (+ chain). FortiGate acts as the server to clients and as a client to the real server.

- Multiple servers on one external IP: cert chosen by matching **SNI ↔ CN**; no match → **first cert in list**.

## 7.8 Application impact

- Outlook 365 cert errors → import CA into Windows store or exempt Exchange.

- **Certificate pinning** apps (e.g., **Dropbox**) / HSTS → must **exempt** domains.

- Other SSL protocols (FTPS, POP3S, SMTPS, STARTTLS, LDAPS, SIP TLS) may also break.

## 7.9 Applying in policy

- SSL profile alone inspects nothing → combine with AV/Web Filter/App Control/IPS.

- Default policy = **no-inspection** → no HTTPS web filtering.

- Web filter / DNS filter / app control on HTTPS → certificate or deep; **AV / IPS → deep inspection**.

- GUI warning icon on deep inspection ("users will likely see certificate warnings…").

- **Decrypted Traffic Mirror** – send copy of decrypted traffic to an interface (accept terms; flow & proxy).

## 7.10 Certificate management

- Avoid warnings: install `Fortinet_CA_SSL` on clients, or use private-CA-signed proxy cert (root on clients).

- **Admin GUI certificate:** default self-signed → accept warning (browser stores it), or use `Fortinet_GUI_Server` + import `Fortinet_CA_SSL` to clients, or company-CA-issued cert.

- Download CA: **System > Certificates** → `.cer` file. Firefox uses its **own store**; IE/Chrome use system store. Import as **trusted root**.

- Import a signing CA: via **SCEP** server or file.

- Local certificates import options:
  1. Generate **CSR** (Certificate Signing Request) on FortiGate (private key stays on FortiGate) → import signed **CER**.
  2. Import **cert + key** files.
  3. Import **PKCS#12 (.pfx)** (cert + key).

- **CRL**: load via **HTTP, LDAP, SCEP** (recommended, auto-update) or file. CRL section visible only after a CRL is loaded and only if the CA cert is imported. CRL distribution point visible in cert details.

- Certificate list sections: **CRL**, **Local CA Certificate** (`Fortinet_CA_SSL`, `Fortinet_CA_Untrusted`, imported signing CAs), **Local Certificate** (device/user certs; CSRs show *Pending*), **Remote CA Certificate** (imported non-signing CAs). **Source**: Factory / User.

---

# 08 Antivirus

## 8.1 Detection techniques (scan order)

1. **Antivirus scan** – exact signature match (fastest).
2. **Grayware scan** – unsolicited programs installed without consent.
3. **AI/ML scan** – zero-day detection in Windows PE (and ELF) files → detected as **`W32/AI.Pallas.Suspicious`**.

- FortiGuard signatures use **CPRL** (Content Pattern Recognition Language) – more efficient than plain signatures.

## 8.2 Additional techniques

- **Virus Outbreak Prevention (VOS)** – file hash queried to FortiGuard Global Threat Intelligence (3rd-party hashes). Needs **outbreak prevention license**; AV engine scan not required.

- **External malware block list** – hash lists (MD5/SHA1/SHA256, one per line, plaintext) on a web server via HTTP(S); create **Security Fabric malware hash connector** → select in AV profile.

- **EMS threat feed** – hashes from FortiClient EMS (Endpoint Management Server).
  - Check order: **local AV DB → EMS feed → external blocklist → FortiGuard outbreak prevention**.

- **CDR (Content Disarm & Reconstruction)** – strips active content (macros, JS, hyperlinks, embedded media) from Office/PDF (incl. in ZIP); HTTP, SMTP, POP3, IMAP; **proxy only**.

- **FortiSandbox** – behavior-based (submit suspicious files).

- **CIFS** (Common Internet File System) scanning supported.

- **ML detection** enabled by default per VDOM (requires AV subscription; AI package via FortiGuard).

## 8.3 Flow vs proxy (antivirus)

- Both use the full DB (**extended** or **extreme** via `use-extreme-db`, model dependent) – similar detection rates.

- Security priority → **proxy** (client comforting disabled). Performance priority → **flow** (CP8/CP9 offload, **NTurbo** – IPS engine fast path; NTurbo not for proxy).

### Flow-based (default for new AV profiles)

- Hybrid: **default (stream-based) scanning** for HTML/JavaScript; **legacy scanning** otherwise.

- Packets forwarded to client while being cached; **last packet held** → IPS engine reassembles file → AV scan:
  - Clean → last packet released.
  - Infected → **connection reset**, last packet never sent → file truncated/unusable. URL cached → **2nd attempt gets block page**.

- More CPU than proxy (transmits & caches simultaneously).

- Legacy scan triggered by: ML detection (on by default), extreme DB, PUP/PUA grayware, mobile malware DB, external blocklist, EMS feed, outbreak prevention, DLP, file filter.

### Proxy-based

1. Client request → FortiGate splits into client↔FGT and FGT↔server.
2. Buffers **entire file** → scans.
3. Clean → forwarded; infected → nothing delivered + **block replacement page immediately**.

- **Client comforting** (HTTP/FTP, `config firewall profile-protocol-options`) – trickles data to avoid timeouts (then no block page on first attempt since data was already sent).

- Proxy-only features: **MAPI & SSH** inspection, **CDR**, **FortiNDR** integration.

- Policy must be **Proxy-based** to select proxy profiles (flow profiles still selectable there).

- **Stream-based scanning** (proxy, default on): large archives decompressed & scanned on the fly; **ZIP, GZIP, BZIP2, TAR, ISO 9660**; **HTTP(S), FTP(S), SCP/SFTP**; not HTTP POST. Not used with DLP, quarantine, outbreak/external/EMS, CDR.

- ≤ 2 GB RAM models: no proxy features since 7.4.4 (review upgrade carefully).

## 8.4 Block page

- Proxy: immediate. Flow: immediate only if detected at stream start; otherwise on 2nd attempt.

- Contents: file name, virus name, host & URL, user/group (if auth), link to **FortiGuard Encyclopedia**.

## 8.5 Protocol options

- Port mappings (**proxy only**), common/web/email options, **Comfort Clients**.

- **Oversize** – block or pass files over buffer limit (`oversize-limit` per protocol); smaller buffer = less latency/RAM but more risk. Use **oversize log** temporarily to tune.

- Compressed files: identify algorithm; **password-protected archives can't be scanned**; decompressed in RAM (limit).

- **Nested archives: default 12 layers**, max usually 100 (more RAM → not recommended).

## 8.6 Logs & monitoring

- **Log & Report > Security Events > AntiVirus** (virus, action, policy ID, profile, detection type, FortiGuard link). Oversize: "Size limit is exceeded".

- Forward Traffic logs show AV action summary. **Security dashboard**; *Advanced Threat Protection Statistics* widget.

## 8.7 Troubleshooting

- Force update: `execute update-av` (needs AV profile applied to ≥1 policy).

- Connectivity: stable internet, DNS resolves **`update.fortinet.net`**, **TCP 443** open; real-time debug: `diagnose debug application update -1` + `diagnose debug enable`.

- Config: correct profile on correct policy, correct protocol ports (proxy), correct SSL inspection.
```
get system performance status        # last 1-minute stats
diagnose antivirus database-info
diagnose autoupdate versions
diagnose antivirus test "get scantime"
```

---

# 09 Web Filtering

## 9.1 Overview

- After TCP handshake, client sends HTTP **GET** → FortiGate extracts host/URL → real-time rating query to FortiGuard → action per profile.

- Components:
  1. **Web content filter** – block pages containing words/patterns.
  2. **URL filter** – static URLs/patterns (block/exempt; also FortiSandbox-discovered malicious URLs).
  3. **FortiGuard category filter**.

- Domain filtering can be too broad → filter by URL path (e.g., block `tumblr.com/hacking` not all of tumblr).

## 9.2 HTTPS and certificate inspection

- TLS handshake: Client Hello (**SNI**) → Server Hello → certificate → Server Hello Done.

- Certificate inspection inspects only the unencrypted handshake: uses **SNI**; if missing, uses cert **CN**.
> [!warning] CN mismatch
> `youtube.com`'s cert CN = `google.com` → client without SNI → FortiGate rates it as google.com.

- Certificate inspection is sufficient for web filtering.

- **Server certificate SNI check** (SSL profile):
  - **Enable** – if SNI doesn't match CN/SAN → use CN domain.
  - **Strict** – mismatch → **close connection**.
  - **Disable** – always rate by FQDN (SNI).

## 9.3 Flow vs proxy web filtering

- Flow: faster response, fewer timeouts; fewer features & actions. **7.4.4+ flow supports safe search and YouTube/Vimeo restrictions**.

- Proxy: transparent proxy; buffers, can modify headers; replacement messages; more latency.

- Policy needs **both an SSL inspection profile (e.g., certificate-inspection) and a web filter profile**.

## 9.4 Profile options

- **Allow websites when a rating error occurs** – otherwise blocked by default.

- **Rate URLs by domain and IP address** – sends both (except private IPs); if categories differ, hardcoded weight decides.

- Proxy feature set exposes extra options (not on ≤2 GB RAM models).

## 9.5 FortiGuard category filtering

- Needs active contract; expiry → **2-day grace period** → then rating errors (blocked by default).

- **FortiManager** can act as local FortiGuard server.

- Actions:

| Action           | Effect                                                      | Log                                 |
| ---------------- | ----------------------------------------------------------- | ----------------------------------- |
| **Allow**        | Permit                                                      | **No log**                          |
| **Monitor**      | Permit                                                      | Log                                 |
| **Block**        | Deny + replacement page                                     | Log                                 |
| **Warning**      | Warning page; user can **Proceed** (warning interval timer) | blocked log, then *passthrough* log |
| **Authenticate** | Requires login from allowed user groups (override interval) | blocked log, then *passthrough* log |

- Replacement messages customizable: **System > Replacement Messages**.

- **Quotas** – time or bandwidth per category per day; reset at **midnight**; applies to **Monitor, Warning, Authenticate** (proxy feature).

- Wrong category? Submit to **Fortinet URL Rating Submission** site, or local **rating override** (changing category ≠ changing action – depends on profile).

## 9.6 Static URL filter

- Checked top-down; first match.

- Actions: **Exempt** (bypass all further inspection), **Block**, **Allow** (continues to FortiGuard filter, content filter, AV…), **Monitor** (allow + log, still inspected).

- Pattern types: **Simple, Regular Expression, Wildcard**.

- **Inspection order:** 1) static URL filter → 2) FortiGuard category → 3) advanced filters (safe search, ActiveX removal…).

## 9.7 Troubleshooting

- `diagnose debug rating` → FortiGuard server list:
  - **Weight** (time zone difference), **RTT**, **Flags** (D = from DNS, I = contract server, T = being timed, F = failed), **TZ**, **FortiGuard-requests**, **Curr Lost** (consecutive), **Total Lost**.

- Default: **HTTPS 443** with **`fortiguard-anycast` enabled** (single anycast IP in list). Disable anycast → alternatives: HTTPS 53/8888, UDP 443/53/8888 (UDP 53 may be blocked by DNS inspection).

- Too many queries → enable **web filter cache**.

- Not filtering? Check SSL profile (≥ certificate inspection), correct web filter profile on policy, policy inspection mode matches profile feature set.

- Logs: quota, category, profile, URL; raw download = plaintext syslog format.

---

# 10 Intrusion Prevention and Application Control

## 10.1 IPS components

- Detects/prevents exploits of known & zero-day threats using signatures, protocol decoders, heuristics, FortiGuard intel; can inspect encrypted payloads (with deep inspection).
1. **IPS signatures** – known attacks; **rate-based signatures** detect anomalies (behavioral, like DoS policies).
2. **Protocol decoders** – parse per protocol spec → detect malformed/invalid traffic, anomalies hidden in legitimate protocols.
3. **IPS engine** – also runs **application control, flow-based AV, flow web filtering, email filtering**.

## 10.2 IPS sensors

- Sensor = collection of **signatures** (manually chosen) and/or **filters** (by target, severity, protocol, OS, application).

- Signature actions: block, allow, monitor (pass), quarantine, reset; **custom signatures** possible.

- Predefined sensors: `default`, `all_default`, `protect_client`, `protect_http_server`, etc.

- Change default action when: vendor patched the vuln (save resources), or **false positive** with custom app (until FortiGuard fixes).

- IPS mainly protects the network from **outside** threats.

## 10.3 Rate-based signatures

- Block when threshold exceeded (count / duration / track by source or destination).

- CLI `rate-mode periodical` → action triggered when threshold reached within duration (vs continuous).

- Use only for protocols you run; temporarily blocklisted clients aren't tracked.

## 10.4 Filter order & tuning

- Entries evaluated **top-down, first match** (like policies) → put likely matches first.

- Avoid too many filters (CPU) and huge signature groups (RAM).

- False-positive outbreak → add signature individually with **Monitor**, or **IP exemptions** (per individual signature only; multiple per signature).

## 10.5 Actions

- **Allow**, **Monitor** (allow + log), **Block** (silent drop), **Reset** (TCP RST), **Default**, **Quarantine** (attacker IP for days/hours/minutes).

- **Packet logging** – stores matching packets (forensics, zero-day, threat hunting) – costs storage/CPU.

- New FortiGuard signatures on hold: `override-signature-hold-by-id` + `signature-hold-time` → action **Monitor** during hold, log "signature is on hold".

## 10.6 Botnet / C&C

- IPS profile **Botnet and C&C**: **Disable / Block / Monitor**.

## 10.7 Applying IPS

- Enable IPS in policy + select sensor; use **deep inspection** for full benefit.

- Security events logged by default. Suspect **false negatives** → set *Log Allowed Traffic* = **All Sessions**.

- Logs: **Log & Report > Security Events > Intrusion Prevention** – review often (e.g., prioritize patching).

## 10.8 IPS troubleshooting

- Short CPU spikes after policy/profile changes = normal; continuous high CPU = investigate.
```
diagnose test application ipsmonitor <option>
  1   → IPS engine status
  2   → toggle IPS engine disable/enable
  5   → toggle IPS bypass (engine runs but doesn't inspect)
  99  → restart all IPS processes
```

- Bypass (5) → CPU drops ⇒ too much traffic for model; CPU stays high ⇒ engine problem → Fortinet support.

- **Fail-open** (IPS socket buffer full / no memory for new sessions):
  - **Disabled (default)** → new packets **dropped**.
  - Enabled → some packets pass **uninspected** (only when availability > security, e.g., data center).
  - Frequent fail-open → find patterns (traffic growth, times of day) → tune profiles, remove IPS from unneeded policies.

## 10.9 Application control basics

- Done by **IPS engine** → always **flow-based** (even in proxy policies).

- Identifies apps by traffic patterns, regardless of port/protocol → good for **P2P** (port randomization, pinholes, encryption changes).

- P2P: more peers = faster download → heavy bandwidth, evasive, hard to block.

- Signatures are **hierarchical** (parent/sub-apps) → e.g., block Meta apps but allow Meta chat; filter e.g. "LinkedIn" shows categories & hierarchy.

## 10.10 Application control profile

- Category actions: **Allow** (no log), **Monitor** (log), **Block** (log), **Quarantine** (block source until expiry + log). *View Signatures* / *View Cloud Signatures* = viewing only.

- Unsure? Start with **Monitor**, then tune. Block is most efficient; Quarantine for apps needing feedback.

- Options:
  - **Network Protocol Enforcement** – allowlist services per port (e.g., only FTP on 21); violation if another service is confirmed, or no confirmed service but not the expected one.
  - **Block applications detected on non-default ports** – compare to FortiGuard signature default ports.
  - **Replacement Messages for HTTP-based Applications** – block page (non-HTTP apps: drop/reset).

- Block page: signature (e.g., Dailymotion), category (Video/Audio), URL, user, group, **policy UUID**. With deep inspection, HTTPS apps also get block pages.

- **Order:** 1) **Application & filter overrides** (top-down) → 2) **Categories**.
> [!example] Override order
> Categories Game & Video/Audio = Block; overrides: Battle.Net & Dailymotion = Monitor → allowed+logged. If a filter override **Excessive-Bandwidth = Block** is placed **above** the Dailymotion override → Dailymotion **blocked**.

- App control runs **before web filtering** → web filter can still block allowed apps; URL filter *Exempt* can't bypass app control.

- Logs: **Security Events > Application Control**; Forward Traffic (policy ID/UUID). **Dashboard > FortiView Applications** to drill down.

---

# 11 IPsec VPN

## 11.1 IPsec fundamentals

- Vendor-neutral protocol suite joining networks over the internet as one logical network.

- Benefits: **Authentication**, **Data integrity (HMAC)**, **Confidentiality (encryption)**. (Null encryption/integrity possible but pointless.)

- Protocols:
  - **IKE** -> Internet Key Exchange – auth, key exchange, negotiation (control channel) – **UDP 500**, **UDP 4500** (NAT-T).
  - **AH** -> Auth Header (IP 51) – integrity only, no encryption → **FortiGate doesn't use AH**.
  - **ESP** -> Encapsulating Security Payload (IP 50) – encrypted payload (data channel).

- Custom IKE/NAT-T port: `config system settings` → `set ike-port <port>` (FortiGate always also listens on UDP 4500).

- Settings must **match on both ends**.

## 11.2 Modes

- **Transport** – protects L4+; keeps original IP header; not routable further → end-to-end only.

- **Tunnel** – encapsulates whole packet + new IP header (site-to-site).

## 11.3 IKE & SAs

- Based on **ISAKMP**. Phase 1 → **IKE SA** -> Security Association (bidirectional, secure channel). Phase 2 → **IPsec SAs** (one inbound + one outbound) to encrypt data. SAs expire & renegotiate.

- IKEv1 vs IKEv2:

| | IKEv1 | IKEv2 |
|---|---|---|
| Exchange | Main/Aggressive + Quick | Single, fewer messages |
| Auth | PSK, signature, **XAuth** | PSK, signature, **EAP** (pass-through only), **asymmetric** auth |
| NAT-T | Extension | Native |
| Reliability | No ACKs | Messages acknowledged |
| Dial-up matching | Peer ID (aggressive+PSK, or main+cert) | Peer ID or **network ID** (any auth) |
| Traffic selector narrowing | No | Yes |

- Course focuses on **IKEv1**.

## 11.4 Topologies

- **Remote access** – FortiGate = **dial-up server**, FortiClient = client; only client can initiate; one config serves many users (one tunnel each).

- **Site-to-site**: simple two peers; **hub-and-spoke** (easy, only hub must be powerful; spoke-to-spoke via hub = slower; hub = SPOF); **full mesh** (n−1 tunnels each; 5 devices → 4 each = 20; low latency, expensive); **partial mesh** (compromise, complex routing).

- More sites → hub-and-spoke cheaper but slower; mesh more fault tolerant.

## 11.5 IPsec Wizard

- Templates: **Site to Site, Hub-and-Spoke, Remote Access, Custom** (manual).

- Builds phase 1/2, address objects, routes, policies; shows diagram & summary. Recommended for beginners.

- Remote Access/FortiClient template enables **Mode Config, XAuth**, etc.

## 11.6 Phase 1 – Network section

- **IP Version** (outer tunnel only), **Remote Gateway** (Static IP / Dialup User / Dynamic DNS), **Interface** (usually WAN; needs route to peer), **Local Gateway** (Primary/Secondary/Specify), **Mode Config**.

- **NAT Traversal** (Enable / **Forced** = always UDP 4500 / Disable) + **Keepalive Frequency**.

- **Dead Peer Detection**:
  - **On Demand** (default) – probes when outbound traffic but no inbound.
  - **On Idle** – probes when no traffic (heavy with many tunnels).
  - **Disabled** – only replies.

- **Forward Error Correction** – fewer retransmits on noisy links, more bandwidth; requires **IPsec offload disabled**.

- Advanced: **Add route** (disable for dynamic routing), **Auto discovery sender** (hub, ADVPN), **Auto discovery receiver** (spoke), **Exchange interface IP**, **Device creation** (interface per dial-up client; disable for performance), **Aggregate member**.

## 11.7 Remote gateway types

- **Dialup User** – peer IP unknown (mobile users, dynamic-IP branches); only the client initiates.

- **Static IP / Dynamic DNS** – peer known; either side can initiate. Two dial-up ends can't work.

- **IKE Mode Config** – DHCP-like (IP, mask, DNS) over IKE; FortiGate = server when remote gateway is Dialup User (extra GUI options), client otherwise; must be enabled on both (FortiClient: on by default).

- **NAT-T** – ESP has no ports → can't traverse NAT; detection → IKE & ESP move to **UDP 4500**.

## 11.8 Phase 1 – Authentication & proposal

- Method: **Pre-shared Key** (same on both) or **Signature** (local cert + CA cert of the peer's issuer).

- IKE **Version**; **Mode**:

| Main (ID protection) | Aggressive |
|---|---|
| 6 packets | 3 packets (faster, scales better) |
| PSK hash **encrypted** – more secure | Hash sent **unencrypted** |
| Peer ID in last packet | Peer ID in **first** packet → choose correct dial-up tunnel when several share an IP |
| Use when both peers know each other's IP/FQDN | Use for multiple dial-up tunnels identified by peer ID |

- **Phase 1 Proposal**: encryption, authentication (hash), **Diffie-Hellman groups** (mandatory in P1; higher = more secure, slower), **key lifetime**, **Local ID**.

- **XAuth** (phase 1.5) – extra username/password:
  - Dial-up server: PAP / CHAP / **Auto Server**; user group: **Inherit from policy** (one tunnel, policies per group) or **Choose** (one tunnel per group).
  - Static/DDNS side: **Client** with credentials.

## 11.9 Phase 2

- Negotiates IPsec SAs over the phase 1 channel; periodically renegotiates.

- **Perfect Forward Secrecy (PFS)** – new DH exchange each rekey (keys not derived from old ones).

- One phase 1 can have **multiple phase 2s** (e.g., different keys per subnet); selected by **selector** match.

- **Selectors (quick mode selectors / encryption domain):** local & remote address (subnet, range, IP, named address, IPv6), protocol, local/remote port (Advanced).
  - Traffic accepted by policy but not matching any selector → **dropped**.
  - Simple approach: selectors `0.0.0.0/0` both sides + filter with **firewall policies**.
  - Point-to-point tunnels: selectors must **match** on both peers.

- **Proposal**: encryption & authentication combos. 3DES heavy; **CHACHA20POLY1305 not hardware-offloaded**; NULL = no encryption. **Replay detection** (local only).

- **Key lifetime**: Seconds (default), Kilobytes, or Both (first reached). Mismatch OK → lowest used.

- **Auto-negotiate** – rekey before expiry & use new SAs immediately; brings tunnel up without traffic (implies keepalive).

- **Autokey Keep Alive** – keeps tunnel up once up, but doesn't bring it up.

- **HW offload**: enabled by default for supported algorithms; disable per tunnel: `config vpn ipsec phase1-interface` → `edit <name>` → `set npu-offload disable`.

## 11.10 Route-based VPN, routing & policies

- **Route-based** (virtual tunnel interface named after phase 1) – recommended; supports dynamic routing, L2TP/GRE over IPsec, redundancy. **Policy-based** = legacy.

- Routing:
  - **Dialup + add-route enabled** → static route to remote subnet added when **phase 2 up** (distance **15**), removed when down.
  - **Dialup + add-route disabled** → use dynamic routing.
  - **Static/DDNS** → **create static routes** via the tunnel interface (active once phase 1 up; traffic triggers phase 2).

- **Policies**: at least one policy using the tunnel interface or the tunnel **won't come up**; typically two (outgoing LAN→tunnel, incoming tunnel→LAN).

- **Redundancy**: partially redundant (only one side has two ISPs) vs fully redundant (both).
  1. Phase 1 per path + **DPD** both ends.
  2. Phase 2 per phase 1.
  3. Static routes – primary **lower distance/priority** than backup (or BGP/OSPF).
  4. Policies for both tunnels.

## 11.11 Monitoring & troubleshooting

- **IPsec widget** – phase 1/phase 2 status, bring up/down per selector or whole tunnel, traffic counters. Tunnel *up* if ≥1 selector up.

- Logs: **Log & Report > System Events > VPN Events** (P1/P2 progress, up/down, DPD failures).
```
diagnose vpn tunnel list [name <tunnel>]   # IPsec SAs
diagnose vpn tunnel up|down|flush ...
get vpn ipsec tunnel details               # counters, selectors, algorithms, keys
diagnose vpn ike gateway list              # phase 1 details
diagnose vpn ike gateway clear [name]      # ⚠️ without name clears ALL phase 1s in ALL VDOMs
diagnose debug application ike -1 ; diagnose debug enable   # IKE debug
```

| Problem                | Tool / cause                                       |
| ---------------------- | -------------------------------------------------- |
| Tunnel doesn't come up | **IKE real-time debug** (error messages)           |
| Tunnel unstable        | DPD packet loss → likely ISP                       |
| Up but no traffic      | **debug flow** – drops, routing, selector mismatch |

---

# 12 SD-WAN Configuration and Monitoring

## 12.1 Concepts

- SD-WAN (Gartner): dynamic, policy-based application path selection over multiple WAN links. Fortinet = **Secure SD-WAN** (built-in NGFW security).

- Built on: IPsec, link monitoring, advanced routing, ISDB, traffic shaping, UTM, load balancing.

- ⚠️ Controls **egress** only; return traffic may use another link.

- Benefits: effective WAN use (**hybrid WAN** – cheap internet + MPLS for critical/failover), cost reduction, better app performance, traffic shaping prioritization.

## 12.2 Use cases

1. **DIA (Direct Internet Access / local breakout)** – multiple underlay internet links (physical, VLAN, LAG, USB modem, FortiExtender); strict security; static default routes (or BGP if advertising public prefix); manual up/down speeds or **bandwidth monitoring service** (speed tests vs FortiGuard).

2. **Site-to-site (corporate)** – hub-and-spoke overlays (dynamic IPsec) over internet/MPLS underlays; usually **BGP**; hub can speed-test spokes for shaping.

3. **RIA (Remote Internet Access / remote breakout)** – spoke internet backhauled to hub → central inspection by a strong hub; also DIA backup.

## 12.3 Building blocks

- **Members** – physical/logical interfaces used to steer traffic; optional **gateway** (next hop).

- **Zones** – groups of members; default zone **`virtual-wan-link`** (can't delete; unassigned members go here).

- **Performance SLAs** – health monitoring.

- **SD-WAN rules** – match criteria + steering strategy.

- **Underlay** = physical ISP links (cable, DSL, fiber, MPLS, 3G/4G/5G/LTE, ATM) – limited by ISP routing, unencrypted. **Overlay** = virtual links over underlays (IPsec) – private addressing, encryption.

- Group underlays and overlays into separate zones (e.g., NAT + strict policies on underlay; no NAT, basic inspection on overlay).

- ⚠️ **Firewall policies reference zones, never individual members.**

## 12.4 Performance SLAs

- Monitor **alive/dead**, **packet loss, latency, jitter** (or weighted mix).

- Detection modes:
  - **Active** – probes to up to **2 servers** (beacons) every **500 ms** by default. Only active can detect alive/dead.
  - **Passive** – measures real traffic on policies with `passive-wan-health-measurement` enabled.
  - **Prefer Passive** – passive; probes only when no traffic.

- **SLA targets** (optional) – thresholds used by strategies like Lowest Cost (SLA).

- **Link status** – probe interval & failures before dead (active/prefer passive).

- Also detects "interface up but destination unreachable" → link marked dead.

## 12.5 SD-WAN rules

- Matching criteria: source IP / interface (`input-device`, `input-device-negate` via CLI) / user / group; destination IP, protocol, port; **Internet Service**; **application** (single, category, group – GUI field hidden by default → enable in `config system global`); **ToS**.

- Strategies (preferred members sorted in **oif list**):
  1. **Manual** – configured order; metrics ignored.
  2. **Best Quality** – best measured metric (latency/jitter/loss/bandwidth…).
  3. **Lowest Cost (SLA)** – members meeting SLA target; ties → **cost**, then config order.
  - **Load balancing** option with Manual (all up members) or Lowest Cost (all members meeting SLA).

- All strategies require the member to have a **valid route** to the destination.

- **Implicit rule** at bottom = standard FIB routing; load balance default **Source IP** (others: Source-Destination IP, Sessions, Volume, Spillover).

- Rules evaluated **top-down, first match**; they **steer**, firewall policies **allow** (need both).
> [!example] Rules
> - `Corp`: LAN-net → Corp-net via overlays (T_INET, T_MPLS), best latency → T_MPLS chosen.
> - `Critical-DIA` / `Non-Critical-DIA`: internet apps via underlays port1/port2 with different strategies.

## 12.6 Rule lookup logic

1. Packet matches rule criteria?
2. FIB lookup for dstip: is best route's interface an SD-WAN member? **No → skip rule.**
3. Find first **acceptable member** in oif list (alive + has route). None → skip rule.
4. Found → forward → then firewall policy check.

- All rules skipped → **implicit rule = standard FIB lookup**.

## 12.7 Policy routes (context)

- Match incoming interface, src/dst, protocol, port. **Highest precedence** (above SD-WAN rules and FIB) → keep them narrow.

- Actions: **Forward Traffic** (dest, outgoing interface & gateway must match a FIB route, else invalid & skipped) or **Stop Policy Routing**.
> [!example] Traffic in port5 from `10.0.1.0/24` to `10.10.10.10` TCP 10444 → forward via port1, gw `192.2.0.2`.

## 12.8 Routing for SD-WAN

- Need valid routes to all destinations via all members you want SD-WAN to choose from.

- Static route to a **zone** → one route per member (ECMP), gateway from member config, **default distance 1**.

- Per-member static route → **default distance 10**, specify gateway if needed.
> [!example] Default route via zone `underlay` → ECMP via port1 & port2; plus `8.8.8.8/32` via port1.

## 12.9 Monitoring

- Forward Traffic logs: **Destination Interface**, **SD-WAN Rule Name** (empty = implicit rule), **SD-WAN Quality** (member + reason, e.g., "lowest latency") – last two disabled by default.

- Sniffer verbosity **4–6** shows interface names: `diagnose sniffer packet any 'tcp[13]&2!=0 and port 443' 4` (SYN to 443).

- `diagnose firewall proute list` – rules as policy routes: `vwl_service` (rule), `vwl_mbr` (member), oif list (preference left→right), **hit count**, last hit; ID matches debug flow.

- Sessions:
```
diagnose sys session filter ...  (filter ? / show / clear)
diagnose sys session list        # IPv4  (session6 list for IPv6)
```
  - Look for policy ID, app ID, `sdwan_mbr_seq` (member), `sdwan_service_id` (rule) – absent if implicit rule.

- GUI: **Network dashboard** widgets (routing, IPsec, SD-WAN – click graph segments to filter, e.g., members with >40% loss); **Network > SD-WAN > SD-WAN Zones** (zones with no members = red icon; traffic by bandwidth/volume/sessions); **SD-WAN Rules** (last used, drag-and-drop order); **Performance SLAs** (last minute graphs; SLA target dotted line; green arrow = responding only, **not** SLA met; failed metric red).

- **System Events** summary (5 min / 1 h / 24 h): **SD-WAN Events** (SLA status, member priority changes – e.g., port2 alive→dead removed from rule), **VPN Events**.

---

# 13 High Availability

## 13.1 FGCP & cluster basics

- **FGCP** -> FortiGate Clustering Protocol – discovery, primary election, synchronization, health monitoring.

- Primary sends its config to members (overwrites most settings) and syncs sessions, FIB, FortiGuard definitions, etc.

- **Heartbeat interfaces** carry sync & hello packets.

- Modes:
  - **Active-passive** – only primary processes traffic; secondaries standby. Secondary fails → primary updates list & waits for it.
  - **Active-active** – primary **distributes supported sessions** to secondaries; all process traffic.

- **Failover** = secondary takes over primary role.

## 13.2 Requirements

- Same **model** (HW or VM), **firmware**, **licensing** (else **lowest** licensing used, e.g., web filter on one only → none), **hard drive config**, **operating mode** (management VDOM NAT/transparent).

- Same **group ID, group name, password, heartbeat settings**.

- Heartbeat interfaces in same broadcast domain or directly connected (2 members); **≥ 2 heartbeat interfaces** recommended; heartbeat **priority – higher preferred** (e.g., port4 priority 20 preferred over port3 priority 10).

- DHCP/PPPoE interfaces → use static during setup, revert after.

## 13.3 Primary election
### Override **disabled** (default)
1. Most **monitored interfaces up**
2. Highest **HA uptime** (difference must be **> 5 minutes**)
3. Highest **priority**
4. Highest **serial number**

- Manual failover: `diagnose sys ha reset-uptime` on primary (resets **HA uptime**, not system uptime). Monitored interface failure or reboot also resets HA uptime.

- `diagnose sys ha status` shows uptime difference: member with `0` = lowest uptime; `reset_cnt` = number of resets.
### Override **enabled**
1. Monitored interfaces up
2. **Priority**
3. HA uptime
4. Serial number

- Preferred primary always wins → failover also when it **returns** (preemption).

- Manual failover: change priorities.

- ⚠️ **Override and priority are NOT synchronized** → set on each member.

## 13.4 Synchronization

- Primary tasks: hello packets, sync config/FIB/DHCP leases/ARP/FortiGuard/IPsec SAs; optional **session sync** (session pickup); in A-A distributes sessions.

- Secondary tasks: hellos; standby (A-P) or process assigned traffic (A-A). Config changes on a secondary propagate, but **best practice: change on primary**.

- **Full sync** on join when checksums differ; then **incremental** (only the change, e.g., one new address object).

- Checksum check every **60 s**; out of sync → every **15 s**; **5 consecutive mismatches** → full resync.

- **Not synchronized:** reserved HA management interface settings (+ its default route), in-band HA management, **override**, **device priority**, virtual cluster priority, **hostname**, ping server HA priority, **licenses** (except FortiToken), cache, GUI dashboard widgets.

## 13.5 Failover types

- **Device failover** – secondaries stop receiving hellos.

- **Link failover** – monitored interface on primary goes down.

- **Remote link failover** – link health monitor to beacons; failover when accumulated **penalty** reaches threshold.

- **Memory-based failover** – memory over threshold for monitoring period.

- **SSD failover** – Ext-fs errors on SSD.

- Event log on failover; optional SNMP traps/alert emails.

- **Session pickup** – sessions continue transparently; ⚠️ sessions terminating on FortiGate (SSL VPN, proxy) restart.

## 13.6 Virtual MAC

- Each interface gets a **virtual MAC** derived from **group ID**, vcluster ID, interface index → ⚠️ two clusters in same broadcast domain with same group ID = MAC conflicts → use different group IDs.

- New primary sends **gratuitous ARP** so switches learn the new port.

- Reserved HA management interface keeps its **real MAC**.

## 13.7 Monitoring HA

- GUI **System > HA**: sync status, role, priority, uptime, sessions; remove device (→ standalone); add columns (checksum, CPU, memory). **HA Status** widget.

- `get system ha status` – cluster health, model, mode, uptime, **election events & reason**, config sync status, per-member sessions/CPU/memory, heartbeat/monitored/remote-link interface status, member roles & serials.

- Config sync:
```
diagnose sys ha checksum cluster       # all members (via heartbeat)
diagnose sys ha checksum show          # this member only
diagnose sys ha checksum recalculate   # if in sync but checksums differ
```
  - Scopes: **global**, **root** (each VDOM), **all**.

- Access a secondary's CLI from primary: `execute ha manage <member_id> <admin_username>` (`?` lists IDs) → `exit` to return.

- Direct access to each member:
  - **Reserved HA management interface** (out-of-band, up to **4**; unique IP per member; separate routing table; can source SNMP traps, logs, auth).
  - **In-band HA management** – unique management IP on a traffic interface.
  - Neither is synchronized.

---

# 14 Diagnostics and Troubleshooting

## 14.1 Know "normal" first

- Baseline = average/normal range; abnormal = deviation (performance: CPU, memory, bandwidth; topology; behavior: flows, protocols, times).

- **Network diagrams** – **physical** (cables, ports, devices) and **logical** (VLANs, subnets, routers, protocols). First thing to attach to a support ticket. Security Fabric topology views help.
> [!example] CPU 75%: normal if baseline 60–69%; a problem if baseline 12–15%.

- Track min/max per time of day/week; use FortiView, dashboard widgets (bandwidth over 1 h/1 day/1 week).

## 14.2 General status

- `get system status` – model, serial, firmware, hostname, license status, system time, AV/IPS/IP reputation DB versions.

- Network layer tests: `execute ping`, `execute traceroute` (`ping6`/`traceroute6` for IPv6). Set source with `execute ping-options source <ip>`.

- ⚠️ Test the **same path** as the problem traffic – from FortiGate **and** from the endpoint (`ping`, `tracert`/`traceroute`). Target may not reply to ICMP.

## 14.3 Packet sniffer

```
diagnose sniffer packet <interface|any> '<BPF filter>' <verbose> <count> <timestamp a|l>
```

- Verbosity:
  1. Headers
  2. Headers + IP data
  3. Headers + Ethernet data
  4. Headers + **interface name**
  5. Headers + IP data + interface name
  6. Headers + Ethernet data + interface name

- `any` = all interfaces. Stop with **Ctrl+C**; check "packets dropped by kernel" → refine filter.

- Timestamp: default relative seconds; `a` = absolute UTC, `l` = local time.
> [!example] `diagnose sniffer packet any 'host 10.0.1.10 and port 443' 4 0 l`

- GUI **Packet Capture** – real-time view, basic filters (host, port, protocol), export **pcap**.

## 14.4 Debug flow (why a packet is dropped/routed)

```
diagnose debug flow filter addr <ip>        # 1. filter (also port, proto, saddr, daddr)
diagnose debug flow show function-name enable
diagnose debug enable                       # 2. enable output
diagnose debug flow trace start <count>     # 3. start
diagnose debug flow trace stop              # 4. stop
diagnose debug disable
```

- SYN output: arrival (src/dst IP, ports, ingress interface) → **new session ID** → route (next hop, egress) → **matched policy ID** → **SNAT**.

- SYN/ACK output: existing session ID (same) → DNAT (reverse) → route.

- If dropped, shows the **reason** (e.g., denied by policy, reverse path check fail).

- GUI **Debug Flow** – Basic (host, port, protocol) / Advanced (src IP/port, dst IP/port, protocol) filters; real-time messages + packet trace downloadable as **CSV**.

## 14.5 Packet flow & offloading

- First checks (ACL, HPE, IP integrity) by **NP** (protect CPU).

- **NP**: offloads established sessions (after session key installed) and supported IPsec crypto.

- **CP**: coprocessor for IPS pattern matching (flow UTM), SSL/TLS for deep inspection, IPsec crypto.

- VMs: same flow but everything on CPU.

## 14.6 CPU & memory

- Latency after excluding media/bandwidth → check CPU/memory; correlate with recent changes.

- GUI **process monitor** (filter, sort, kill).

- `diagnose sys top` – top processes; **Shift+P** sort CPU, **Shift+M** sort memory. Common processes: `ipsengine`, `scanunitd`, `fgfmd` (FortiGuard/FortiManager), `forticron`, `newcli`, `miglogd`, `cmdb`, `sshd`, `httpsd`.

- `get system performance status`.

## 14.7 Memory conserve mode

- Thresholds (% of RAM; defaults red **88**, extreme **95**, green **82**):
  - Above **red** → **enter conserve mode**.
  - Above **extreme** → **all new sessions dropped** (regardless of config).
  - Below **green** → **exit**.

- In conserve mode: **no config changes accepted**, **no quarantine actions** (incl. FortiSandbox submission).

- **IPS `fail-open`** (`config ips global`) – applies to any IPS failure (high CPU or memory): enable → new sessions pass uninspected; disable → dropped. ⚠️ **NTurbo doesn't support fail-open** (accelerated sessions dropped).

- **`av-failopen`** (`config system global`) – proxy-based and flow-based AV traffic while in conserve mode (below extreme):
  - **off** – new sessions with content scanning blocked; active sessions continue.
  - **pass** (default) – new sessions pass uninspected until conserve mode ends.
  - **one-shot** – pass uninspected and **keeps bypassing even after** leaving conserve mode until setting changed or reboot.

- Check: `diagnose hardware sysinfo conserve`.

---

# 15 FortiGate in the Cloud

## 15.1 Threats & challenges

- Top threat: **cloud misconfiguration** (>51% of surveyed pros), then malware, insecure interfaces/APIs, data exfiltration, unauthorized access, + all usual NGFW threats.

- Challenges: who is responsible (shared responsibility – provider secures infrastructure, **customer secures in the cloud**), which architecture, regulatory compliance.

## 15.2 Fortinet cloud solutions
| Customer initiative | Solution |
|---|---|
| Migrating/extending apps to cloud | Secure connectivity – FortiGate |
| Data center transformation | FortiGate, FortiWeb, FortiCASB, FortiAnalyzer, FortiManager, FortiSandbox |
| Consuming **SaaS** | **Visibility & control only** – FortiCASB, FortiSandbox Cloud, FortiMail, FortiClient (no IPsec/WAF to SaaS) |
| Building cloud-native apps | Application security – FortiWeb, FortiAppSec Cloud, FortiCNP, FortiDevSec |

- Pillars: **Native integration**, **Broad protection**, **Management & automation** (APIs, automation recipes, DevOps).

- Fortinet adds to, doesn't replace, native cloud security.

## 15.3 FortiGate VM in the cloud

- Deploy from AWS/Azure/Google marketplaces or templates.

- Adds what native services lack: **VPN topologies (full/partial mesh), SD-WAN, dynamic routing**, IPS, app control, web filtering, deep inspection; integrates with e.g. **AWS GuardDuty** feeds.

- Licensing:
  - **PAYG / on-demand** – billed hourly (monthly) via cloud subscription by instance type/size; total = hourly rate + infrastructure. Best for **variable/short-lived** use.
  - **BYOL** – license from partners, added during setup; pay cloud for compute/storage/network + Fortinet for license/support (24/7 with enterprise bundle). Versions: **perpetual, term, Flex-VM**. Best for **always-on** VMs.
  - **FortiFlex** – prepaid points-based enterprise licensing tracked in FortiCloud.

- Marketplace deploy: search → **Create** → choose plan/size → fill specs → **Review + create** validates.

- Use cases: block unauthorized access, ATP/NGFW + sandboxing, **North-South** (internet ↔ cloud) and **East-West** (VM ↔ VM lateral movement) inspection, data protection in transit, site-to-site VPN, remote access VPN, SD-WAN.

- Simple topology: FortiGate with **port1 external** (public IP) & **port2 internal**; protected VMs route through FortiGate.

## 15.4 AWS

- Components: **EC2** (VM instances), **VPC** (isolated virtual network), **Internet Gateway (IGW)**.

- **Regions & AZs** – **39 regions, 123 AZs**; regions isolated, no auto replication, inter-region data transfer charged, features vary. AZs = isolated data centers with low-latency links; best practice: spread across AZs. A FortiGate can't span AZs (use load balancer between AZs). AZ naming: `us-east-1a`.

- **VPC**: defined per **region**, spans all AZs; base **CIDR** (e.g., `10.0.0.0/16`); multiple VPCs allowed; contains subnets, routing, instances.

- **Subnets**: belong to **one AZ**; **public** = route to IGW (doesn't imply public IPs), **private** = no IGW route; within VPC CIDR.
  - Reserved: **.1 intrinsic router**, **.2 AWS DNS**, **.3 future use** → FortiGate uses .4+ (DHCP handles it).

- **Intrinsic router** – built-in hypervisor-level routing service (not a box you manage); first IP of each subnet = default gateway of the ENI; routes between subnets.

- **Internet gateway** – route table target for internet traffic + NAT for instances with public IPv4/EIP; instance must have public IP/EIP to use the internet.

- **ENI** – virtual NIC; attributes (IP, MAC, security group) move with it; primary ENI can't be detached; **can't move between AZs**.

- **Source/destination check** – enabled by default; **disable on FortiGate private ENIs** to route traffic not addressed to itself.

- **Elastic IP (EIP)** – static public IPv4; associate with instance or ENI (ENI preferred → move all attributes at once for failover).

- **Route tables**: main route table by default; custom ones associated to subnets; targets are objects (ENI, IGW, NAT GW), not IPs; instances always use intrinsic router then redirected. OS static routes possible but hurt automation.
> [!example] Route tables
> Main: `10.10.0.0/16 → local`. Public subnet custom: `10.10.0.0/16 → local`, `0.0.0.0/0 → igw-id`.

- **Traffic flows:**
  1. **Same subnet** – ARP & send directly (looks like Ethernet, but handled by AWS fabric).
  2. **Between subnets** – default VPC route allows all; ENI sends to intrinsic router MAC; hypervisor service delivers directly to destination hypervisor.
  3. **To internet** – IGW attached, route table default → IGW, subnet association, public IP on ENI; OS only knows private IP (e.g., `10.10.1.4`); IGW does **SNAT** outbound and DNAT on replies.
  4. **From internet** – same requirements; IGW performs **DNAT** public IP → private ENI IP.

## 15.5 Azure

- Components: **Azure VM**, **VNet**, **Azure NAT Gateway** (outbound internet for private subnets).

- **Regions** (multiple data centers each), **region pairs** (replication against disasters), feature availability varies; **global services** (Azure AD, Traffic Manager, Azure DNS) need no region.

- **Availability zones** – ≥ **3** per enabled region; independent power/cooling/networking.

- **VNet** – layer 3 overlay, your network in Azure; subnets in same region; isolated by default; ≥1 address space (can have several); dynamic (DHCP, may change on reboot) or static (reserved) IPs; VM public IP = NAT entry in Azure fabric; VMs in different subnets route directly.

- **Routing**:
  - **System routes** (default – all subnets communicate).
  - Override with **UDRs** (like policy routes) and/or **BGP** (ExpressRoute, VNet Gateway).
  - Same prefix priority: **UDR > BGP > system**; but **most specific prefix always wins** (system `10.0.3.0/24` beats BGP `10.0.0.0/16`).
  - **Azure Route Server** – BGP between NVAs (FortiGate) and the Azure SDN.
> [!example] Azure inspection
> VMs reach internet by default through Azure SNAT. To inspect, UDR on subnet 3: `0.0.0.0/0 → 10.0.1.4` (FortiGate). Same for subnet-to-subnet inspection. VM with its own public IP bypasses FortiGate. FortiGate can even use one interface (port1→port1 policy).

- **Public IPs (Standard SKU)**: **static only**, **secure by default** (NSG needed to allow inbound), AZ options (non-zonal/zonal/zone-redundant), **routing preference**, **global tier** (cross-region LB). SKU must match load balancer SKU.

- **Connecting VNets**: **VNet peering** (incl. global), **VPN gateway**, ExpressRoute, Virtual WAN, or **FortiGate IPsec**.

- **NSGs** – stateful L4 allow/deny ACLs on **NIC or subnet**; only for VNet-connected resources (not PaaS); misconfigured NSGs → troubleshooting trap.

## 15.6 Knowledge check
1. FortiGate VM features not in native AWS → **A. Advanced content inspection**
2. Needed for internet access for instances with public IPs → **B. Internet gateway**
3. Purpose of a VNet → **A. Segment resources within Azure**

---

# 16 FortiSASE

## 16.1 Problems with traditional architecture

- **Inconsistent security** – remote workers "untrusted" (VPN), branch users "trusted"; BYOD internet traffic not under corporate policy → malware brought back in.

- **No visibility/control** over remote SaaS traffic.

- **Performance** – backhauling everything over VPN; VPN grants broad network access (lateral malware spread).

## 16.2 SASE

- Secure access for hybrid/remote users to apps/data anywhere; converges cloud-delivered security + networking.

- Goals: secure internet access for off-net endpoints, low latency (**nearest POP**), dynamic scaling, distribute load across POPs (no single choke point), **zero trust** ("never trust, always verify").

- SASE = **SD-WAN** (on-prem networking/security) + **SSE** (Security Service Edge, cloud):
  - **SWG** & **FWaaS** – web/threat protection.
  - **ZTNA** – explicit identity-based app access.
  - **CASB** – SaaS access & data protection.

- **Fortinet unified SASE** = **FortiSASE (SSE)** + **Secure SD-WAN**, both on **one FortiOS** and one agent (FortiClient); FortiGuard services everywhere (thin edge, secure edge, remote users).

## 16.3 Use cases & capabilities

1. **SIA – Secure Internet Access** – secure browsing; FWaaS + SWG (FortiGuard intel).
2. **SPA – Secure Private Access** – ZTNA or SD-WAN integration.
3. **SSA – Secure SaaS Access** – shadow IT visibility, DLP.

- Other features: **ZTNA** everywhere (agentless support too), **FortiCASB** (API/out-of-band), inline CASB (web filter + app control), **DLP**, **DEM** (Digital Experience Monitoring – SaaS/device/path/LAN health), **RBI** (Remote Browser Isolation – render risky sites in remote container), SSO via **SAML**.

## 16.4 SIA deployments

- Protects via common policies: IPS, app control, web/DNS filtering, antimalware, sandboxing, antibotnet/C&C; **full SSL inspection included at no extra cost**; traffic sent to nearest POP (geolocation).
1. **Agent-based** (most common) – **FortiClient** → **IPsec VPN tunnel** (default) to FortiSASE acting as firewall; VPN policy applies security profiles; supports **ZTNA tags**/compliance checks.
2. **Agentless (SWG)** – no FortiClient, **no ZTNA tags**; FortiSASE distributes a **PAC file** (explicit web proxy); only **HTTP/HTTPS** secured, other traffic goes direct; profiles shareable with agent mode; ideal for **unmanaged devices** (contractors, temps). Proxy settings set per endpoint or pushed centrally.
3. **Thin edge / LAN extension** – **FortiExtender or FortiGate** at a site discovers the **FortiSASE access controller (AC)** → IPsec tunnel → **VXLAN** over it (layer 2 between FortiSASE and site LAN). FortiGate edge: offload inspection + SD-WAN steering to FortiSASE.
4. **Branch access** via FortiGate or third-party router.

- **Authentication**: local users, RADIUS, LDAP, **SAML SSO** (service provider = FortiSASE; IdP = identity system). *User Onboarding SSO* page: SP fields prefilled → add to IdP; enter IdP config on FortiSASE.

## 16.5 SPA options

1. **Direct app access (no POP)** – for latency-sensitive apps; ZTNA enforced but **no inline inspection**.
2. **Through FortiSASE POPs** – inline inspection + SD-WAN optimization POP ↔ SD-WAN hub/datacenter FortiGate; for mission-critical apps.

- Both: continuous user/device posture verification.

- **SD-WAN + FortiSASE**: end-to-end optimization, SSL inspection/CASB/FWaaS at POP, prioritize critical apps, best path selection.

## 16.6 SSA

- **Inline CASB** (data in motion): app control with IPS protocol decoders (nonstandard ports too); web filter + deep inspection can **modify HTTP headers** to restrict tenant access (e.g., only corporate SaaS tenant).

- **DLP**: sensitive data patterns → allow/block/log.

- **Out-of-band CASB** (data at rest): API to SaaS via **FortiCASB portal** (included with per-user/per-endpoint licensing; configured independently of FortiSASE).

---

# Quick Reference

## Ports
| Port | Use |
|---|---|
| TCP 443 | GUI, FortiGuard (anycast default), updates |
| UDP 500 / 4500 | IKE / NAT-T (ESP in UDP) |
| IP 50 / 51 | ESP / AH (AH not used by FortiGate) |
| UDP 514 | Logs to FAZ/syslog (TCP when reliable logging) |
| TCP 8000 | FSSO collector → FortiGate |
| UDP 8002 | FSSO DC agent → collector |
| TCP 445 / 139 | FSSO polling & workstation verification (SMB) |
| TCP 389 / 636 | LDAP (cleartext) / LDAPS |
| UDP 53, 8888, 443 | Alternative FortiGuard rating ports (anycast disabled) |

## Default values
| Item | Default |
|---|---|
| Operation mode | NAT |
| GUI address | https://192.168.1.99 (admin / blank) |
| Admin idle timeout | 5 min |
| Trusted hosts | 0.0.0.0/0 |
| Disk log retention | 7 days |
| FortiCloud free logs | 7 days (paid 1 year) |
| FAZ mode | Analyzer |
| `block-session-timer` | 30 s |
| `match-vip` | enabled (since 7.2.4) |
| IP pool type | Overload |
| VIP type | Static NAT; ARP reply enabled |
| Static route distance / priority | 10 / 1 |
| SD-WAN zone route distance / member route | 1 / 10 |
| Dial-up IPsec auto route distance | 15 |
| ECMP algorithm | Source IP |
| RPF mode | Feasible path (loose) |
| `auth-on-demand` | implicit |
| FortiToken OTP interval | 60 s; 2 free FTM per FortiGate |
| FSSO collector log level / size | Warning / 10 MB |
| SSL profile on new policy | no-inspection |
| AV profile mode | Flow-based |
| Nested archive depth | 12 (max ~100) |
| IPS fail-open | disabled |
| `av-failopen` | pass |
| DPD mode | On Demand |
| IPsec key lifetime type | Seconds |
| HA override | disabled |
| HA checksum check | every 60 s (15 s if out of sync, 5 fails → full resync) |
| SD-WAN SLA probe interval | 500 ms |
| Conserve thresholds | red 88 / extreme 95 / green 82 % |

## Essential CLI commands
```
# System
get system status
get system performance status
diagnose sys top                      # Shift+P CPU, Shift+M memory
diagnose hardware sysinfo conserve
diagnose autoupdate versions
execute update-av
# Logging
execute log filter ... / execute log display
# Routing
get router info routing-table all | database
diagnose firewall proute list
# Sessions / packets
diagnose sys session filter ... ; diagnose sys session list
diagnose sniffer packet <if> '<filter>' <1-6> <count> <a|l>
diagnose debug flow filter ... ; diagnose debug flow trace start <n>
# Auth / FSSO
diagnose test authserver ldap|radius ...
diagnose debug authd fsso list | server-status
diagnose debug fsso-polling detail
diagnose debug application fssod -1
# Web filter / IPS / AV
diagnose debug rating
diagnose test application ipsmonitor 1|2|5|99
diagnose antivirus database-info
# IPsec
diagnose vpn tunnel list [name X]
get vpn ipsec tunnel details
diagnose vpn ike gateway list | clear
diagnose debug application ike -1
# HA
get system ha status
diagnose sys ha checksum cluster | show | recalculate
diagnose sys ha reset-uptime
execute ha manage <id> <admin>
# Always finish debugs with
diagnose debug disable ; diagnose debug reset
```

## Order-of-operations cheat sheet

- **Policy matching:** top-down first match → implicit deny.

- **Route lookup:** policy routes → ISDB routes → SD-WAN rules → FIB → drop (ICMP unreachable).

- **Route selection:** longest prefix → distance → metric (same protocol) → priority (static) → ECMP.

- **HA election (override off):** monitored ifaces → uptime (>5 min) → priority → serial. *(override on: priority before uptime)*

- **AV scan:** AV signatures → grayware → AI/ML. **Hash checks:** local DB → EMS → external list → outbreak prevention.

- **Web filter:** static URL → FortiGuard category → advanced filters.

- **App control:** overrides (top-down) → categories; app control runs **before** web filter.

- **IPS sensor entries:** top-down first match.

- **Azure route priority (same prefix):** UDR → BGP → system.

## Classic exam traps

- [ ] HTTP admin access hidden on GUI by default; WAN role hides PING.

- [ ] If all admins have trusted hosts and you're not in any → no login page at all.

- [ ] Source can be address **or** ISDB, not both; no user in destination.

- [ ] `match-vip` only on DENY policies.

- [ ] Static NAT VIP SNAT applies only if VIP used in an enabled inbound policy.

- [ ] Routing happens before policy lookup → policies must follow routing.

- [ ] Standby/inactive routes not in routing table (only in database).

- [ ] FortiToken can't be registered on two FortiGates → FortiAuthenticator.

- [ ] DNS must be allowed in an auth policy; 2FA not with explicit proxy.

- [ ] DC agent version must match collector; Local group mode needs collector Advanced mode.

- [ ] Never set workstation verify interval to 0; `SSO_Guest_Users` incompatible with active auth.

- [ ] Certificate inspection = only web filtering & app control; AV/IPS need deep inspection.

- [ ] Never import `Fortinet_CA_Untrusted`; `Ignore` hides bad certs from users.

- [ ] Deep-inspection CA needs `cA=True` + `keyCertSign`.

- [ ] CDR, MAPI/SSH, FortiNDR = proxy only; app control always flow.

- [ ] Allow web filter action = no log; Monitor = log.

- [ ] Flow AV: virus at end of file → reset, block page only on 2nd attempt.

- [ ] Password-protected archives can't be scanned.

- [ ] AH not used by FortiGate; IPsec needs a firewall policy to come up.

- [ ] Aggressive mode sends PSK hash unencrypted; use for multiple dial-ups by peer ID.

- [ ] CHACHA20POLY1305 not offloaded; FEC requires offload disabled.

- [ ] `diagnose vpn ike gateway clear` without a name clears everything.

- [ ] SD-WAN only steers egress; policies reference zones, not members; green arrow ≠ SLA met.

- [ ] HA override/priority/hostname not synced; licenses mismatch → lowest wins.

- [ ] Same HA group ID in same broadcast domain → virtual MAC conflict.

- [ ] Conserve mode: no config changes; above extreme → all new sessions dropped; NTurbo ignores fail-open.

- [ ] AWS: subnet = one AZ; first 3 IPs reserved; disable source/dest check on FortiGate; ENI can't change AZ.

- [ ] Azure: most specific route wins over UDR priority; Standard public IP static & closed by default (NSG).

- [ ] FortiSASE agentless = no ZTNA tags, web traffic only (PAC file).
