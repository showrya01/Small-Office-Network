# Small Office Network Infrastructure

A small office network built in **Cisco Packet Tracer** for three departments: HR, IT and Finance. The lab demonstrates VLANs, trunking, inter-VLAN routing, DHCP, ACLs, DNS and an internal HTTP portal.

## 1. Topology

**Devices:** Cisco 1941 router, Cisco 2960 switch, one server and six PCs.

![Complete network topology](images/01-topology.webp)

## 2. IP addressing plan

| Department | VLAN | Network | Gateway |
|---|---:|---|---|
| HR | 10 | `192.168.10.0/24` | `192.168.10.1` |
| IT | 20 | `192.168.20.0/24` | `192.168.20.1` |
| Finance | 30 | `192.168.30.0/24` | `192.168.30.1` |
| Server | 20 | `192.168.20.10/24` | `192.168.20.1` |

## 3. Switch configuration

### Create VLANs and assign access ports

Run on the **2960 switch CLI**:

```text
enable
configure terminal
vlan 10
 name HR
vlan 20
 name IT
vlan 30
 name FINANCE
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
interface range fa0/5-6
 switchport mode access
 switchport access vlan 30
interface fa0/7
 switchport mode access
 switchport access vlan 20
end
show vlan brief
```

Port mapping: Fa0/1–2 HR, Fa0/3–4 IT, Fa0/5–6 Finance, Fa0/7 server.

**Result — VLAN membership:**

![VLAN configuration output](images/02-vlans.png)

### Configure the router uplink as a trunk

Run on the **switch CLI**:

```text
enable
configure terminal
interface gigabitEthernet0/1
 switchport mode trunk
end
show interfaces trunk
```

**Result — trunk status:** Gi0/1 is trunking with 802.1Q; VLANs 10, 20 and 30 are active.

![Trunk configuration output](images/03-trunk.png)

## 4. Router configuration

### Router-on-a-stick (inter-VLAN routing)

The router G0/0 connects to switch G0/1. Run on the **1941 router CLI**:

```text
enable
configure terminal
interface gigabitEthernet0/0
 no shutdown
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
show ip interface brief
```

**Result — router interfaces:** G0/0 and subinterfaces G0/0.10, G0/0.20 and G0/0.30 show `up/up`.

![Router interface status](images/04-router-interfaces.png)

### DHCP configuration

The router provides DHCP for the three departments. Addresses `.1` through `.10` are excluded in each subnet. Run on the **router CLI**:

```text
enable
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
ip dhcp pool IT
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.20.10
ip dhcp pool FINANCE
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.20.10
end
show ip dhcp binding
show ip dhcp pool
```

**Result — DHCP bindings:** six client leases are shown in the three department subnets.

![DHCP client bindings](images/05a-dhcp-bindings.png)

**Result — DHCP pools:** HR, IT and Finance pools are shown. The captured output also contains an old empty pool named `It`; remove it if it is still present, then capture a clean result:

```text
enable
configure terminal
no ip dhcp pool It
end
show ip dhcp pool
```

![DHCP pool output](images/05b-dhcp-pools.png)

### Department access control (ACL)

The ACL blocks direct IP traffic between HR and Finance in both directions. Other IP traffic is permitted. Run on the **router CLI**:

```text
enable
configure terminal
ip access-list extended DEPARTMENT-SECURITY
 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
interface gigabitEthernet0/0.10
 ip access-group DEPARTMENT-SECURITY in
interface gigabitEthernet0/0.30
 ip access-group DEPARTMENT-SECURITY in
end
show access-lists DEPARTMENT-SECURITY
```

**Result — ACL rules and match counters:**

![ACL verification](images/06-acl.png)

## 5. Server services and verification

The server is connected to switch Fa0/7 in VLAN 20. Configure these settings in **Server > Desktop > IP Configuration**:

| Setting | Value |
|---|---|
| IP address | `192.168.20.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.20.1` |
| DNS server | `192.168.20.10` |

In **Server > Services**:

- **DNS:** turn On and add an A record: `portal.company.test` → `192.168.20.10`.
- **HTTP:** turn On and edit `index.html` to show the Company Internal Portal page.
- **FTP:** turn On and configure lab accounts with the required permissions. Do not publish FTP passwords.

### DNS test

From a PC command prompt, run:

```text
nslookup portal.company.test
```

**Result — DNS lookup:** the hostname resolves to `192.168.20.10`.

![DNS lookup result](images/07-dns-lookup.png)

### Website test

From a PC, open **Desktop > Web Browser** and enter:

```text
http://portal.company.test
```

**Result — Company Internal Portal:**

![Company Internal Portal](images/08-company-portal.webp)

## 6. Other verification commands

Run these from a PC command prompt when checking client settings and connectivity:

```text
ipconfig /all
ping 192.168.10.1
ping 192.168.20.10
tracert 192.168.20.10
nslookup portal.company.test
```

Use the gateway IP that matches the PC's department when running the first ping. On the router, these commands help inspect the ACL and interfaces:

```text
show ip interface brief
show access-lists
show ip interface gigabitEthernet0/0.10
show ip interface gigabitEthernet0/0.30
show ip dhcp binding
show ip dhcp pool
```

## 7. Mistakes and what we learned

| Issue | Fix / lesson |
|---|---|
| Router link was down | Checked the cable, connected router G0/0 to switch G0/1, and enabled G0/0 with `no shutdown`. Check Layer 1 and interface status first. |
| IT DHCP pool had an incorrect network and a duplicate entry | Corrected the pool to `192.168.20.0/24` with gateway `192.168.20.1`. Remove the obsolete empty pool `It` if it remains. |
| PCs retained old DNS settings | Renewed their DHCP configuration so they received DNS server `192.168.20.10`. |
| HR-to-Finance ping failed after the ACL | This was expected: the ACL is designed to block HR↔Finance traffic. A failed ping can be a successful security test. |
| Portal name was typed as both `.local` and `.test` during the lab | The captured DNS test verifies `portal.company.test`; use that name consistently. |
| Ping worked but did not prove the web service worked | Tested HTTP separately in the browser. Ping checks IP reachability, not whether the website service is available. |

## 8. Test status and remaining checks

**Verified in the lab:** VLAN assignments, trunk, router subinterfaces, six DHCP leases, ACL rules, DNS lookup, and the portal opening by domain name. Same-VLAN communication and inter-VLAN routing were also tested before ACL application.

**Still to verify before describing every feature as complete:**

- After ACL application, test HR-to-IT and Finance-to-IT access, and IT-to-HR and IT-to-Finance access.
- Confirm HR-to-Finance and Finance-to-HR remain blocked.
- Complete an FTP login, directory listing, upload and download test; file transfer was not fully confirmed in the captured evidence.
- Remove the obsolete DHCP pool `It` if it remains, then update the DHCP pool screenshot.
- Save and reopen the final `.pkt` file and repeat the key tests.

## 9. GitHub files

Recommended repository contents:

```text
Small-Office-Network/
├── README.md
├── Small-Office-Network.pkt
└── images/
    ├── 01-topology.webp
    ├── 02-vlans.png
    ├── 03-trunk.png
    ├── 04-router-interfaces.png
    ├── 05a-dhcp-bindings.png
    ├── 05b-dhcp-pools.png
    ├── 06-acl.png
    ├── 07-dns-lookup.png
    └── 08-company-portal.webp
```

Upload the `.pkt` file after saving your final Packet Tracer lab. Screenshots are supporting evidence; the `.pkt` file lets others open the network themselves.
