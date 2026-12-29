# Six networks, one router, in 3D

A small office network in 3D, for anyone who wants to see how a router’s access lists (ACLs) work. Pick two devices, press Ping, and watch the router read its rules line by line.

[![The router reads the list for messages from Guest. Rule 20 fits, so the message to Finance stops there.](docs/ping.jpg)](https://lennypaz.github.io/network-acl-visualizer/)

**[Try it in your browser](https://lennypaz.github.io/network-acl-visualizer/)**

This was my part of a team project for LIS 4488 at Florida State University in spring 2026. I planned the network in Cisco Packet Tracer first and then programmed this page. It’s a simulation. The addresses are examples, and this isn’t FSU’s network.

## What you can do

- Ping from any of the six devices to any other. If the sender’s network has a list, the router reads it from the top, and the first rule that fits decides.
- See why a failed ping doesn’t prove much. Of the 30 possible pings, 16 work. In 8 the router stops the message. In 6 the message arrives and a rule stops the reply.
- Read the four access lists next to the scene. A counter next to each rule shows how often it matched.
- Press Before to put the same six devices on one hub, which copies every message to all the others.
- Drag to turn the scene, and scroll or pinch to zoom. Space pings or goes to the next rule, and `?` lists the other keys.

## How it’s built

- One file, `index.html`, in plain JavaScript. There’s no build step.
- Three.js r128 draws the scene and GSAP moves it.
- The network: six VLANs on one Cisco 2960 switch, one trunk cable to a Cisco 2911 router (router on a stick), and four extended access lists. Management and Servers have no list.
- Every time the page loads, it checks its rules against a table of all 30 pings and writes the result to the browser console.

Every network except Guest can still reach Management. That’s what I’d close next.

## How to run it

```bash
git clone https://github.com/LennyPaz/network-acl-visualizer.git
```

Open `index.html` in a browser. There’s nothing to install. You need an internet connection, because Three.js, GSAP and the fonts load from the web.

How I planned and tested the network: [Six networks, one router on LennyPaz.com](https://LennyPaz.com/work/network-rules/)
