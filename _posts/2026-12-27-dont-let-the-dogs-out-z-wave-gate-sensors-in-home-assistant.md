---
layout: post
title: "Don't Let the Dogs Out! Z-Wave Gate Sensors in Home Assistant"
date: 2026-12-27
categories: [home assistant, z-wave, automation, 3d printing]
youtube_id: eQWlcPdm_Ok
---

{% include youtube-embed.html id="eQWlcPdm_Ok" %}

To let my robot mower into the backyard, I have to leave the side gate open. That puts me one open door away from the dogs taking themselves on a self-guided tour of the neighborhood, and we just added a puppy named Sierra to the mix. In this video I put Z-Wave sensors on all three of our fence gates and build a Home Assistant automation that yells at me if I open the mudroom door while a gate is open.

## What's Covered

The sensors are the same Zooz XS Long Range open/close sensors I used in my [mailbox video](/blog/mailbox-alerts-in-home-assistant-from-100-yards-with-zwave-long-range), and they talk back to Home Assistant through the ZWA-2 antenna. What they don't come with is a good way to mount them to a double gate made of pipe, so I made my own.

I designed version one in FreeCAD. It worked, but it was bulky, it needed a separate waterproof case, and it gave me false opens because the magnet was coming at the face of the sensor instead of the edge. For version two I let Claude do the drawing by driving SolidCraft, a parametric CAD app, through its MCP server. Claude drew it, I printed it and tested it on the gate, then I came back in and told it what was wrong. The result uses way less plastic, seals the sensor in with a printed TPU gasket, and lines the magnet up with the edge of the sensor. Together with a larger, stronger magnet, that made the false opens go away.

## The Automation

When the mudroom door opens, Home Assistant checks whether any of the three gate sensors reads open. If one does, it announces it over every speaker in the house and names the gate: "Don't let the dogs out, the side gate is open." If all the gates are closed, it stays silent.

## Products Used

- **[Zooz XS Long Range Open/Close Sensor (ZSE41)](https://www.thesmartesthouse.com/collections/zooz-700-series-xs-sensors/products/zooz-z-wave-plus-700-series-xs-open-close-sensor-zse41)** — One for each gate.
- **[Home Assistant Connect ZWA-2](https://www.home-assistant.io/connect/zwa-2)** — The Z-Wave antenna that connects the sensors to Home Assistant.
- **Project Source Ceramic Block Magnets (3-pack)** — Stronger than the magnet that comes with the sensor, so a little play in the latch doesn't read as open.
- **Worm clamps** — Hold the mounts to the gate pipe.
- **[3D-Printed Gate Sensor Mounts (MakerWorld)](https://makerworld.com/en/models/3936311-zse41-gate-sensor-mount-for-pipe-gates#profileId-4580075)** — Print them in ASA, not PLA, which will warp and get brittle in direct summer sun. The gasket is TPU.
- **[SolidCraft](https://github.com/bherbruck/solidcraft)** — The parametric CAD app Claude used to draw version two.

---

*Some links in this post are affiliate links. If you make a purchase through these links, I may earn a small commission at no extra cost to you.*
