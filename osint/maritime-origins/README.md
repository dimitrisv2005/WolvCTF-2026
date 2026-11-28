# Maritime Origins

**Category:** OSINT
**Flag:** `wctf{9189158}`

## The challenge

A single photo of a large vessel ([`Maritime_Origins.png`](Maritime_Origins.png)). Identify the ship; the flag is its origin / identifier.

## The solve

The vessel is a **powership** — a floating power station. Reverse-image searching and matching the distinctive hull/superstructure leads to a marine-traffic database entry for the **Karadeniz Powership Osman Khan**.

![Vessel identified on MarineVesselTraffic](solve-vessel.png)

Its particulars:

- **Name:** KARADENIZ POWERSHIP OSMAN KHAN
- **Former name:** Pacific Triangle (2013)
- **Type:** Power Station Vessel
- **Flag:** Liberia
- **IMO:** **9189158**
- **MMSI:** 636011235 · **Call sign:** ELXS8 · **Built:** 2000

The **IMO number** is the ship's permanent, unique identifier ("maritime origins" / the ship's identity), and that's the flag:

```
wctf{9189158}
```

## Takeaway

For "identify this ship" OSINT: the **IMO number** is the stable key (it never changes across renames/reflaggings, unlike MMSI or name). Reverse image search → a vessel tracker (MarineTraffic, VesselFinder, MarineVesselTraffic) → read off the IMO.

```
wctf{9189158}
```
