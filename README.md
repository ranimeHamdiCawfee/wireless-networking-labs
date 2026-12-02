# Wireless Security and Management Labs (Packet Tracer)

Two Cisco Packet Tracer labs, each built from scratch, covering wireless network setup and authentication. Every lab folder has its own detailed README, screenshots and `.pkt` file.

## Labs

| Lab | Folder | Summary |
|---|---|---|
| WPA Enterprise with RADIUS | [`wpa-enterprise-radius/`](wpa-enterprise-radius/) | A Linksys WRT300N authenticates laptops through a RADIUS server (WPA + TKIP, per-user credentials). |
| Basic WLAN on a WLC | [`wlc-basic-wlan/`](wlc-basic-wlan/) | A Cisco WLC manages a lightweight AP, and a wireless host joins a new WPA2-PSK WLAN. |

## Lab 1: WPA Enterprise with RADIUS

- **Devices:** Linksys WRT300N, RADIUS server, 2 laptops (PT-LAPTOP-NM-1W module)
- **Network:** 192.168.1.0/24, with the AP as the RADIUS client (port 1645)
- **Skills:** AAA server setup, WPA Enterprise on an access point, per-user wireless login
- **Result:** both laptops authenticate with their own username and password and can ping the AP and the server

## Lab 2: Basic WLAN on a WLC

- **Devices:** ISR4331 router, 3650 switch, WLC-2504, LAP-PT, server, admin PC, wireless laptop
- **Network:** router-on-a-stick with VLAN 5 (wireless clients) and VLAN 200 (management), DHCP on the router
- **Skills:** WLC setup wizard, creating a WLAN and a dynamic interface, WPA2-PSK, FlexConnect local switching
- **Result:** the LAP joins the WLC and the host gets 192.168.5.3 by DHCP and reaches the server

## Concepts covered

- **RADIUS / AAA:** central authentication, authorization and accounting
- **WPA vs WPA2:** TKIP (legacy, weak) vs AES-CCMP; Personal (PSK) vs Enterprise (802.1X)
- **WEP:** obsolete and easily cracked, not to be used
- **Autonomous AP vs lightweight AP + controller:** standalone configuration vs central management

## Requirements

- Cisco Packet Tracer (versions with WLC-2504 and PT-LAPTOP-NM-1W support)

## Notes

- All usernames, passwords and shared secrets in these labs are lab-only values. Do not reuse them anywhere real.
- Use Fast Forward Time in Packet Tracer if wireless links or AP joins take a while to appear.
