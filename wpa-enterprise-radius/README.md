# Lab: WPA Enterprise on a Linksys Access Point with a RADIUS Server

Packet Tracer lab built from scratch (no starter `.pka` file). A Linksys WRT300N authenticates wireless clients through a RADIUS server using WPA Enterprise (WPA + TKIP).

## Objectives

- Configure a RADIUS (AAA) server in Packet Tracer
- Configure WPA Enterprise on a Linksys wireless router
- Connect laptops with per-user credentials
- Understand WPA, WPA-TKIP and WEP

## Background: what is RADIUS?

RADIUS (Remote Authentication Dial In User Service) is a client/server protocol that provides centralized AAA: **Authentication**, **Authorization** and **Accounting**. Network devices (the RADIUS clients, here the access point) forward login requests to the RADIUS server, which verifies the credentials and tells the device whether to grant access.

## Topology

```
Laptop 1 ))) 
              Linksys WRT300N --- RADIUS Server
Laptop 2 )))
```

## Addressing

| Device | IP address |
|---|---|
| Linksys WRT300N | 192.168.1.1/24 |
| RADIUS Server | 192.168.1.2/24 (gateway 192.168.1.1) |
| Laptop 1 | 192.168.1.3/24 |
| Laptop 2 | 192.168.1.4/24 |

## Configuration

### Linksys AP

- Config > LAN: IP 192.168.1.1, mask 255.255.255.0
- Config > Wireless:
  - SSID: `Default`
  - Authentication: WPA
  - RADIUS server IP: 192.168.1.2
  - Shared secret: `deltapassword`
  - Encryption: TKIP

### RADIUS server

- Config > FastEthernet0: IP 192.168.1.2/24, gateway 192.168.1.1
- Config > Services > AAA: Service On, port 1645
  - Client name: `Linksys`
  - Client IP: 192.168.1.1 (the AP's IP address)
  - Secret: `deltapassword`
  - Server type: Radius
- User setup:

| Username | Password |
|---|---|
| user1 | test |
| user2 | test2 |

### Laptops

Each laptop has its wired module replaced by **PT-LAPTOP-NM-1W** (power off, swap, power on).

| Laptop | IP | User ID | Password |
|---|---|---|---|
| Laptop 1 | 192.168.1.3 | user1 | test |
| Laptop 2 | 192.168.1.4 | user2 | test2 |

Wireless settings on both: SSID `Default`, authentication WPA, encryption TKIP.

> These credentials and the shared secret are lab-only values. Do not reuse them anywhere real.

## Verification

- Each laptop shows a wireless link to the router in the topology
- Each laptop can ping 192.168.1.1 and 192.168.1.2
- A laptop with a wrong username or password does not associate

## Screenshots

### 1. Topology
Server, Linksys WRT300N and two laptops. The wired link to the server is up (green triangles) and both laptops show a wireless link to the router.

![Topology](screenshots/01-topology.png)

### 2. Linksys wireless settings
SSID `Default`, WPA authentication, RADIUS server 192.168.1.2 with the shared secret, TKIP encryption.

![Linksys wireless settings](screenshots/02-linksys-wireless-wpa-radius.png)

### 3. RADIUS server (AAA)
AAA service on, port 1645, client `Linksys` (192.168.1.1) and the two users.

![RADIUS server AAA](screenshots/03-radius-server-aaa.png)

### 4. Laptop 1 wireless configuration
WPA with User ID `user1`, TKIP, static IP 192.168.1.3/24.

![Laptop 1 config](screenshots/04-laptop0-wireless-config.png)

### 5. Laptop 2 wireless configuration
WPA with User ID `user2`, TKIP, static IP 192.168.1.4/24.

![Laptop 2 config](screenshots/05-laptop1-wireless-config.png)

### 6. Connectivity test
Pings from a laptop to 192.168.1.2 (server), 192.168.1.3 and 192.168.1.4: 0% loss.

![Ping test](screenshots/06-ping-test.png)

## Definitions

**WPA (Wi-Fi Protected Access):** a wireless security standard created to replace WEP. It improves encryption and authentication. Personal mode uses a pre-shared key. Enterprise mode authenticates each user through a RADIUS server (802.1X), as in this lab.

**WPA-TKIP (Temporal Key Integrity Protocol):** the encryption method of the original WPA. It generates a new key for every packet and adds a message integrity check. It was designed as a stopgap for hardware built for WEP and is now considered weak. WPA2/WPA3 with AES-CCMP replaced it.

**WEP (Wired Equivalent Privacy):** the original Wi-Fi security protocol (1997). It uses RC4 encryption with static 40- or 104-bit keys and a short initialization vector. It has serious design flaws and can be cracked in minutes, so it should not be used.

## Notes

- The PDF screenshot shows a client IP of 192.168.2.3 in the AAA table. The lab text says to use the AP's address, so 192.168.1.1 was used.
- In production, place the RADIUS server behind a router (with ACLs) or a firewall.
- Use Fast Forward Time if the wireless link takes a while to appear.

## Files

- `wpa-enterprise-radius.pkt`: the Packet Tracer file (add it after saving)
- `screenshots/`: the six screenshots above (`01-topology.png` to `06-ping-test.png`)
