---
title: "A 3D-Printed Sidecar Guard for the Fiber Modem at the MPOE"
description: "Living-room Calix GigaPoint ONT needed a wall guard before family arrived. Fusion blocked me, so I designed it in OpenSCAD with Claude."
summary: "Problem, a few design rounds with Claude in OpenSCAD, and a functional guard on the living-room wall."
tags: ["homelab", "3d-printing", "openscad"]
keywords: ["homelab", "3D printing", "OpenSCAD", "fiber ONT", "Calix GigaPoint", "MPOE", "FDM"]
showDate: true
date: 2026-10-10
showTableOfContents: true
showBreadcrumbs: true
showSummary: true
showTaxonomies: true
showAuthor: true
draft: false
feature: "*feature*"
featureAlt: "ISP MPOE sidecar guard block-print header"
thumbnail: "*thumb*"
thumbnailAlt: "ISP MPOE sidecar guard block-print header"
cover: "*feature*"
coverAlt: "ISP MPOE sidecar guard block-print header"
images:
  - "feature.jpg"
---

Our fiber ONT (Calix GigaPoint 803G) hangs on a single-gang plate in the living room with the patch cord, Ethernet, and power just sitting in open air. It worked fine until we rearranged the room and that wall started seeing more traffic. Fiber bend radius stopped being someone else's problem.

I mostly design and print mechanical parts and shells. This is that kind of job: a mount, a cover, clearances, no new holes in the wall. Our niece was coming into town, so "someday" turned into ASAP.

## Why OpenSCAD (and Claude)

First stop was Fusion 360, which is what I learned CAD on. Account and login nonsense ate the afternoon. OnShape was next and I did not want a whole new UI while also cleaning for guests.

OpenSCAD was already on the machine. Parametric boxes, clearances, and dovetails fit it better than a one-shot mesh export anyway. And with AI in the loop, writing the geometry as parameters and iterating on source made more sense than fighting a cloud CAD seat.

I used **Claude** for the design work. The pattern was simple back-and-forth:

1. Claude proposes a round and says what passed vs what blocks a print
2. I answer with numbered takes (mount idea, cable path, what to measure)
3. Claude ships a `vN` folder: source, on-wall render, STLs
4. We look at the picture, fix the next obvious failure, repeat

That gate ("do not print yet") mattered more than I expected.

## The rounds

### v1: parts without a product

First pass was a sleeve and cap modeled from a photo. The STLs looked fine in isolation. Nothing held any of it on the wall, and the window tops were long flat bridges that would sag on FDM. Pretty render, dead end for install.

{{< figure
    src="media/v1/gigapoint_guard_v1_front.png"
    alt="v1 sleeve and cap render"
    caption="v1: sleeve + cap only. No mount, flat window tops."
>}}

### v2: mount works, cable path does not

v2 put a sidecar on the existing plate screws, rounded the window tops, and added a rail into a hanger. Mechanically better. The on-wall view still failed the eyeball test: ports facing up forced fiber and Ethernet across the open face of the wall plate.

| Front | Angle |
| :---: | :---: |
| {{< figure src="media/v2/gigapoint_guard_v2_onwall_front.png" alt="v2 on-wall front" caption="v2 front" >}} | {{< figure src="media/v2/gigapoint_guard_v2_onwall_angle.png" alt="v2 on-wall angle" caption="v2 angle" >}} |

### v3: ports down, print it

v3 flipped the modem ports down and added a jack cover so cords drop into a coil under the unit. Cap got real snap tabs. This is the round that left the printer and went on the wall.

| On-wall | X-ray |
| :---: | :---: |
| {{< figure src="media/v3/gigapoint_guard_v3_onwall_front.png" alt="v3 on-wall front" caption="v3 on-wall" >}} | {{< figure src="media/v3/gigapoint_guard_v3_onwall_xray.png" alt="v3 x-ray" caption="v3 x-ray" >}} |

### Later pass (not on the wall)

There is a later design sitting in source: shorter cable path, rail moved onto the cap. I have not committed the living-room wall to it.

| On-wall | X-ray |
| :---: | :---: |
| {{< figure src="media/later/later_onwall_front.png" alt="later design on-wall" caption="Later design" >}} | {{< figure src="media/later/later_onwall_xray.png" alt="later design x-ray" caption="Later x-ray" >}} |

## On the wall

Gray sparkle filament, same two plate screws, no new holes. LEDs stay readable through the face. Cable drops out the bottom and runs the baseboard. Sidecar hangs left; lower bay carries a small raised mark. Functional only.

{{< figure
    src="media/install/assembly-on-wall.jpg"
    alt="GigaPoint in the printed guard on the living-room wall"
    caption="Hung: sleeve, sidecar left, cable down the baseboard."
>}}

Before the modem went on, plate-side only. White dual-jack insert stays put. Vertical channel on the right is the hanger rail.

{{< figure
    src="media/install/mount-on-wall.jpg"
    alt="Printed mount and jack cover on the wall plate"
    caption="Mount + jack cover. Hanger channel on the right."
>}}

## Files

The v3 pack is what is on the wall: OpenSCAD source, the on-wall scene, and the four STLs (mount, cover, sleeve, cap).

[Download gigapoint-guard-v3.zip](files/gigapoint-guard-v3.zip) (53,165 bytes)

SHA-256:

```text
f1cb5762b2f56cca51057cf6badf78294a9c22e7e282717111c7906edc60e19b
```

To check the download is intact, hash it and compare against the line above:

```bash
sha256sum gigapoint-guard-v3.zip        # Linux
shasum -a 256 gigapoint-guard-v3.zip    # macOS
```

```powershell
Get-FileHash gigapoint-guard-v3.zip     # Windows PowerShell (SHA-256 by default)
```

Measure your modem and wall plate before printing. The clearances are tuned to my printer.

## Related

Same measurement pain is why I want a hand-tracked design bench next (Leap Motion + video). That post is still in the draft pile.
