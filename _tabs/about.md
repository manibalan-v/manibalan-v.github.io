---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

I'm Manibalan Vanaraj, an embedded software engineer working on Wi-Fi access point firmware built on
OpenWrt and Qualcomm QSDK. Most of my day goes into field issues: reading AP logs and packet
captures, decoding kernel crashes, chasing deadlocks, and fixing hostapd, driver and daemon code.
Before that I worked on EasyMesh (prplMesh) and Wi-Fi 7 MLO on prplOS.

## What this blog is

Hands-on notes from labs I run on my own machine with public open-source code, mostly on
`mac80211_hwsim`, so anyone can repeat them without hardware. Each post has the commands, the real
output and captures, and links to the upstream code. Scripts and captures live in
[wifi-labs](https://github.com/manibalan-v/wifi-labs).

Topics I'm working through:

- Association, the 4-way handshake, WPA3-SAE and PMF
- 802.11k/v/r and how band steering really moves clients
- Wi-Fi 7 Multi-Link Operation (MLO)
- EasyMesh, IEEE 1905.1 and prplMesh
- RADIUS Disconnect (RFC 5176) and captive portals
- Kernel oops decoding, D-state hangs and deadlocks
- VLANs, bridges and GRE tunnels on plain Linux

## Disclaimer

Everything here is my own work and my own opinion. No employer or customer code, logs or data
appear on this site.

## Contact

[LinkedIn](https://www.linkedin.com/in/manibalan-v-401018209) ·
[GitHub](https://github.com/manibalan-v)
