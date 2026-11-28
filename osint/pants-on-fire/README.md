# Pants On Fire

**Category:** OSINT
**Flag:** `wctf{great-bear-lake}`

## The challenge

A satellite image ([`challenge.png`](challenge.png)) showing smoke plumes over a landscape of lakes and boreal terrain. "Pants on fire" → **wildfires**. Find *where* this is.

## Investigation

The scene is clearly a **true-colour satellite view of wildfire smoke** over a region dotted with large lakes — the kind of imagery NASA and ESA publish as "image of the week" features. So this is a reverse-image / source-hunting problem: find the agency article the picture came from.

A dead end worth noting: one strong candidate was ESA's *"Fires near Vancouver, Canada"* image — also smoke over a northern landscape — but the lake pattern and terrain don't match the Pacific Northwest.

## The solve

The image matches NASA **Earthdata**'s *Worldview Image of the Week*: **"Wildland Fires Billowing Near Great Bear Lake"** (July 2026) — wildfire smoke across Canada's Northwest Territories, by **Great Bear Lake**.

![NASA Earthdata source article](solve.png)

The location is the flag:

```
wctf{great-bear-lake}
```

## Takeaway

Geolocating satellite imagery: match the distinctive **hydrography** (lake shapes/arrangement) and reverse-search against the big publishers of weekly satellite features — NASA Earth Observatory / Earthdata Worldview, ESA, Copernicus. The large, uniquely-shaped lake in frame narrows it fast.

```
wctf{great-bear-lake}
```
