# Lab: Configure a Basic WLAN on a Wireless LAN Controller (WLC)

Packet Tracer lab built from scratch (no starter `.pka` file). A Cisco WLC manages a lightweight access point (LAP), and a wireless host joins a new WPA2-PSK WLAN.

## Objectives

- Connect to the WLC web GUI and read the Monitor screen
- Create and enable a WLAN on the controller
- Secure the WLAN with WPA2-PSK
- Connect a wireless host and verify connectivity

## Topology

```
Server --- R-1 --- SW-1 --- WLC-1
                    |  \
                    |   Admin PC
                  LAP-1          (Wireless Host connects over the air)
```

## Addressing table

| Device | Interface | IP address |
|---|---|---|
| R-1 | G0/0/0 | 172.31.1.1/24 |
| R-1 | G0/0/1.5 | 192.168.5.1/24 |
| R-1 | G0/0/1.200 | 192.168.200.1/24 |
| SW-1 | VLAN 200 | 192.168.200.100/24 |
| LAP-1 | G0 | DHCP |
| WLC-1 | Management | 192.168.200.254/24 |
| Server | NIC | 172.31.1.254/24 |
| Admin PC | NIC | 192.168.200.200/24 |
| Wireless Host | Wireless NIC | DHCP |

## Devices and cabling

| Device | Packet Tracer model |
|---|---|
| R-1 | ISR4331 |
| SW-1 | 3650-24PS |
| WLC-1 | WLC-2504 |
| LAP-1 | LAP-PT |
| Server, Admin PC | Server-PT, PC-PT |
| Wireless Host | Laptop-PT with WPC300N module |

- R-1 G0/0/0 to Server
- R-1 G0/0/1 to SW-1 G1/0/1
- SW-1 G1/0/2 to WLC-1 (port 1)
- SW-1 G1/0/3 to LAP-1
- SW-1 G1/0/4 to Admin PC

## Configuration

### R-1 (router-on-a-stick + DHCP)

```
hostname R-1
interface g0/0/0
 ip address 172.31.1.1 255.255.255.0
 no shutdown
interface g0/0/1
 no shutdown
interface g0/0/1.5
 encapsulation dot1Q 5
 ip address 192.168.5.1 255.255.255.0
interface g0/0/1.200
 encapsulation dot1Q 200 native
 ip address 192.168.200.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.5.1 192.168.5.2
ip dhcp excluded-address 192.168.200.1
ip dhcp excluded-address 192.168.200.100
ip dhcp excluded-address 192.168.200.200
ip dhcp excluded-address 192.168.200.254
ip dhcp pool VLAN5
 network 192.168.5.0 255.255.255.0
 default-router 192.168.5.1
ip dhcp pool VLAN200
 network 192.168.200.0 255.255.255.0
 default-router 192.168.200.1
```

### SW-1

```
hostname SW-1
vlan 5
 name WLAN-5
vlan 200
 name Management
interface vlan 200
 ip address 192.168.200.100 255.255.255.0
 no shutdown
ip default-gateway 192.168.200.1
interface range g1/0/1 - 3
 switchport mode trunk
 switchport trunk native vlan 200
 switchport trunk allowed vlan 5,200
interface g1/0/4
 switchport mode access
 switchport access vlan 200
```

The AP port is a trunk because FlexConnect local switching places SSID-5 traffic directly on VLAN 5.

### End devices

- Server: 172.31.1.254/24, gateway 172.31.1.1
- Admin PC: 192.168.200.200/24, gateway 192.168.200.1
- Wireless Host: DHCP
- LAP-1: gets its address by DHCP on VLAN 200 and discovers the WLC

### WLC-1 initial setup wizard

Opened at `http://192.168.200.254` from the Admin PC.

| Field | Value |
|---|---|
| System name | WLC-1 |
| Management IP / mask / gateway | 192.168.200.254 / 255.255.255.0 / 192.168.200.1 |
| Management VLAN ID | 0 (untagged) |
| Admin user / password | admin / ciscO123 |
| DHCP server | 192.168.200.1 |

The wizard requires at least one wireless network, so a placeholder WLAN (SSID-5, WPA2 Personal, Management VLAN) was created and removed afterwards.

### WLC-1 GUI (`https://192.168.200.254`)

1. **Controller > Interfaces > New**: `WLAN-5`, port 1, VLAN 5, IP 192.168.5.254/24, gateway 192.168.5.1, DHCP server 192.168.5.1
2. Removed the wizard's placeholder WLAN
3. **WLANs > Create New**:
   - Profile name: `Floor 2 Employees`
   - SSID: `SSID-5`
   - ID: 5
   - Status: Enabled
   - Interface: `WLAN-5`
   - Security: WPA+WPA2, WPA2 Policy (AES), PSK, passphrase `Cisco123`
   - Advanced: FlexConnect Local Switching and Local Auth enabled
4. **Save Configuration**

> The passwords above are lab-only values taken from the lab instructions. Do not reuse them anywhere real.

## Connecting the host

1. Wireless Host > Desktop > PC Wireless > Connect tab
2. Select `SSID-5`, choose WPA2-Personal, enter the passphrase
3. Link Information confirms the connection to LAP-1

## Verification

- LAP-1 joined the WLC (it received 192.168.200.2 by DHCP), and the Monitor page shows 1 AP up
- Wireless Host connected to SSID-5 and received 192.168.5.3/24 by DHCP (gateway 192.168.5.1)
- Ping to the WLAN gateway (192.168.5.1): 4 of 4 replies
- Ping to the Server (172.31.1.254): 3 of 4 replies (the first request timed out because of ARP, which is normal)

## Questions from the lab

**What can be learned from the Monitor Summary screen?**
WLC operating information, known access points, connected clients, and detected rogue APs and clients.

**Is the WLC connected to an AP?**
Yes, one AP, shown in the Access Point Summary.

**What does the All APs screen show?**
AP name, IP address, model, MAC, software version, operational status, and power source.

**What does the WLANs screen show for the new WLAN?**
WLAN name, SSID, security policy, and admin status.

## Troubleshooting notes

- The WLC web page must be opened with HTTPS after the setup wizard.
- If the host gets no DHCP address, untick FlexConnect Local Switching/Auth so the WLC tunnels traffic through the WLAN-5 interface.
- Use Fast Forward Time in Packet Tracer while STP converges and the AP joins.
- Forgetting to tick **Enabled** or to click **Apply** are the most common mistakes.

## Screenshots

### 1. Topology
All links are up, and the wireless link from the host to LAP-1 is visible.

![Topology](screenshots/01-topology.png)

### 2. WLC Monitor Summary
The Access Point Summary shows one AP, and the controller summary shows the management IP 192.168.200.254.

![WLC Monitor Summary](screenshots/02-wlc-monitor-summary.png)

### 3. All APs
LAP-1 is registered with the controller at 192.168.200.2.

![All APs](screenshots/03-wlc-all-aps.png)

### 4. Controller interfaces
The `WLAN-5` interface uses VLAN 5 and IP 192.168.5.254, next to the management and virtual interfaces.

![Interfaces](screenshots/04-wlc-interfaces.png)

### 5. WLANs list
The `Floor 2 Employees` WLAN (ID 5, SSID-5) is enabled with WPA2 and PSK.

![WLANs list](screenshots/05-wlc-wlans-list.png)

### 6. WLAN security settings
WPA+WPA2 with WPA2 policy, AES encryption, and PSK authentication enabled.

![WLAN security tab](screenshots/06-wlan-security-tab.png)

### 7. Host link information
The wireless host is connected to the access point.

![Link information](screenshots/07-host-link-information.png)

### 8. Host IP configuration
The host received 192.168.5.3 by DHCP, with gateway 192.168.5.1.

![IP configuration](screenshots/08-host-ip-configuration.png)

### 9. Connectivity test
Ping to the WLAN gateway and to the server.

![Ping results](screenshots/09-host-ping-results.png)

## Files

- `wlc-basic-wlan.pkt`: the Packet Tracer file 
