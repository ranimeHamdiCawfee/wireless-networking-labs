# Networking Labs

Hands-on wireless networking labs built from scratch in Cisco Packet Tracer. Each lab folder has its own README with the topology, addressing, configuration, verification steps, and screenshots.

## Labs

| Lab | Summary | Topics |
|---|---|---|
| [WLC basic WLAN](wlc-basic-wlan/) | A Cisco wireless LAN controller manages a lightweight AP. A new WPA2-PSK WLAN is created, and a wireless host joins it and reaches the server. | WLC, LAP, WLAN, VLANs, router-on-a-stick, DHCP, FlexConnect, WPA2-PSK |
| [WPA Enterprise with RADIUS](wpa-enterprise-radius/) | A Linksys access point authenticates wireless clients through a RADIUS server, with one account per user. | RADIUS, AAA, WPA, TKIP, 802.1X |

## Tools

- Cisco Packet Tracer
- Cisco IOS CLI (router and switch configuration)
- WLC web GUI

## Repository structure

```
networking-labs/
├── wlc-basic-wlan/
│   ├── README.md
│   ├── wlc-basic-wlan.pkt
│   └── screenshots/
└── wpa-enterprise-radius/
    ├── README.md
    ├── wpa-enterprise-radius.pkt
    └── screenshots/
```

## How to use

1. Open the `.pkt` file of a lab in Cisco Packet Tracer.
2. Read the lab's README for the addressing table, configuration, and verification steps.
3. Compare your own setup against the screenshots.

## Notes

- All usernames, passwords, and shared secrets in these labs are throwaway values from the lab exercises. Do not reuse them on real networks.
- The labs were rebuilt from scratch because no starter files were provided, so small details may differ from the original lab instructions. Each README notes these differences.
