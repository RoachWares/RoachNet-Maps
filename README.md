<p align="center">
  <img src="https://roachnet.org/assets/readme/roachnet-maps.png" width="100%" alt="RoachNet Maps: offline map packs for the Maps pane, with no tile server.">
</p>

# RoachNet Maps

These are the offline map packs for RoachNet's Maps pane. Each pack is a PMTiles file of vector tiles that RoachNet draws on your Mac, with no tile server and no web view. Once a pack is downloaded, that part of the map works without a connection.

**Maps 2026-10** · 57 packs, about 18 GB in all · [Maps guide](https://roachnet.org/docs/guides/maps/)

## What's in the release

The packs are attached to the [2026-10 release](https://github.com/RoachWares/RoachNet-Maps/releases/tag/maps-2026-10). There's one for each of the 50 states and the District of Columbia, one for each of five territories (American Samoa, Guam, the Northern Mariana Islands, Puerto Rico and the U.S. Virgin Islands), and a low-detail map of the whole world (`global-min`).

`packs-inventory-2026-10.json` lists every pack with its size in bytes and its SHA-256, so you can check a download.

## Getting packs

You don't need to download packs yourself. In RoachNet, install the ones you want from [RoachNet Apps](https://roachnet.org/docs/guides/apps-and-packs/), or choose **Install base maps**, which also queues the world map. If a download stalls, it picks up where it left off instead of starting over. Packs are stored in `~/RoachNet/storage/maps/pmtiles`.

If you downloaded a pack by hand, you can check it like this:

```sh
shasum -a 256 delaware_2026-10.pmtiles
```

The result should match that pack's `sha256` in the inventory.

## Credit

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), built with [Protomaps](https://protomaps.com/). RoachNet shows this credit on the map.

## Help

The docs are at [roachnet.org/docs](https://roachnet.org/docs/). If something's wrong with a pack, email [support@roachwares.org](mailto:support@roachwares.org).

---

<sub>RoachNet is made by RoachWares LLC.</sub>
