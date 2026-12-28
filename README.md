# Six networks, one router, in 3D

Pick two devices, press Ping, and watch a Cisco router read its rules line by line and decide.

I built this network in Cisco Packet Tracer first, for LIS 4488 (Network Administration for the Information Professional) at Florida State University in spring 2026. This page shows it in 3D. It's a simulation in the browser, and nothing in it is a real network.

How I built it: [LennyPaz.com](https://lennypaz.com/work/network-rules/)

## What it shows

- Six networks (VLANs) on one Cisco 2960 switch, with one cable to a Cisco 2911 router. This is called router on a stick.
- Four extended access lists (ACLs), each checked when a message comes in to the router from its network. Management and Servers have no list.
- How the router reads a list: from the top, and the first rule that fits decides.
- Why a failed ping doesn't prove much. Of the 30 possible pings, 16 work. In 8, the router stops the message and tells the sender ("Destination host unreachable"). In 6, the message arrives and the reply is stopped, so the sender only sees "Request timed out".
- Before: the same six devices on one hub, which copies every message to all the others.

Every time the page loads, it checks its rules against a table of all 30 pings and writes the result to the browser console.

Every network except Guest can still reach Management. That's what I'd close next.

## How to run it

1. Download this repository.
2. Open `index.html` in a browser.

There's nothing to install or build. You need an internet connection, because Three.js r128, GSAP and the fonts load from the web.

## Controls

| Key | What it does |
|---|---|
| Space | Ping, or go to the next rule |
| B / A | Before / After |
| M | Sound on or off |
| R | Reset the view |
| L | Labels on or off |
| C | Set the counters to 0 |
| F | Camera follows the message, on or off |
| ? | Help |

Drag to turn the scene, and scroll or pinch to zoom. While the router reads its rules, a click or a tap on the scene goes to the next one.

## The network

```
        [Cisco 2911 router]
                 |
                 | G0/0, one trunk cable (802.1Q)
                 |
        [Cisco 2960 switch]
       /   /    |    |    \   \
   Mgmt Finance Sales Staff Server Guest
```

| VLAN | Name | Subnet |
|---|---|---|
| 10 | Management | 10.10.10.0/24 |
| 20 | Finance | 10.10.20.0/24 |
| 30 | Sales | 10.10.30.0/24 |
| 40 | Staff | 10.10.40.0/24 |
| 50 | Servers | 10.10.50.0/24 |
| 60 | Guest | 10.10.60.0/24 |

## Author

Lenny Paz, Florida State University
