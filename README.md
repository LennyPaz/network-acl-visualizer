# Network ACL Visualizer

An interactive 3D visualization of enterprise network segmentation using VLANs and extended ACL enforcement on a Cisco router-on-a-stick topology. Built for LIS 4488 (Network Administration for the Information Professional).

## What it shows

- 6 VLANs (Management, Finance, Sales, Staff, Servers, Guest) connected through a Cisco 2960 switch and a 2911 router-on-a-stick.
- Inter-VLAN routing controlled by extended ACLs applied inbound on each subinterface.
- A live, interactive ACL evaluation: pick a source and destination, hit PING, and watch the router walk rule-by-rule through the matching ACL until it permits or denies the packet.
- The "stateless ACL" surprise — some pings fail because the *reply* is dropped on the way back, not the request.
- A "Before" mode that shows what an unsegmented (hub-style) network looks like: every frame floods to every device.

## How to run

It's a single self-contained HTML file. No build tools, no install.

1. Clone or download this repo.
2. Open `index.html` in Chrome.

That's it. All dependencies (Three.js r128, GSAP) load from CDN.

## Controls

| Key | Action |
|---|---|
| Space | Fire ping (or advance ACL evaluation step) |
| B / A | Toggle Before / After mode |
| M | Mute audio |
| R | Reset camera |
| L | Toggle device labels |
| C | Clear ACL hit counters |
| F | Follow packet camera |

Mouse: drag to rotate, scroll to zoom. Two-finger trackpad supported.

## Topology

```
        [Cisco 2911 Router]
              |
              | G0/0 trunk (802.1Q)
              |
        [Cisco 2960 Switch]
       /  /  |  |  \  \
    Mgmt Fin Sales Staff Server Guest
```

| VLAN | Name | Subnet |
|---|---|---|
| 10 | Management | 10.10.10.0/24 |
| 20 | Finance | 10.10.20.0/24 |
| 30 | Sales/Marketing | 10.10.30.0/24 |
| 40 | General Staff | 10.10.40.0/24 |
| 50 | Servers | 10.10.50.0/24 |
| 60 | Guest | 10.10.60.0/24 |

## Author

Lenny Paz — Florida State University, LIS 4488
