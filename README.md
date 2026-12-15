# Nova Scotia Compliant Hunting Maps (Free KMZ Packs)

![Nova Scotia Compliant Hunting Zones](./ns-compliant-hunting-maps/Minimal%20Tabloid%20Landscape.jpg)

A free, lightweight geospatial dataset and offline-ready map package for hunters in **Nova Scotia, Canada**. Built in **ArcGIS Pro** using provincial open datasets, these maps combine accessible Crown Land and permitted Wilderness Areas with statutory firearm discharge safety setbacks across Nova Scotia's 12 Deer Management Zones (DMZs 101–112)—providing a zero-cost, offline-capable alternative for field navigation in **Google Earth** and mobile GPS tools.

## Download Regional Map Packs (.KMZ)

Click any file below, then click **Download raw file** (or the download icon) on the file view page:

| Region | Coverage | File |
| :--- | :--- | :--- |
| **Western Nova Scotia** | Western & South Shore DMZs | [`Hunt_Zone_West_LayerToKML.kmz`](./ns-compliant-hunting-maps/Hunt_Zone_West_LayerToKML.kmz) |
| **Central / Eastern Mainland** | Central & Eastern Mainland DMZs | [`Hunt_Zone_East_LayerToKML.kmz`](./ns-compliant-hunting-maps/Hunt_Zone_East_LayerToKML.kmz) |
| **Cape Breton** | Cape Breton Island DMZs | [`Hunt_Zone_CapeBre_LayerToKML.kmz`](./ns-compliant-hunting-maps/Hunt_Zone_CapeBre_LayerToKML.kmz) |

## How to Use on Your Phone (Free)

1. Install the free **Google Earth** app on iOS or Android (or any outdoor GPS app that supports `.kmz` overlays).
2. Download the `.kmz` file for your hunting region to your device.
3. Open the file and select **Import / Open in Google Earth** (choose *Map Items* if prompted).
4. Pan and zoom across your target area while online to cache satellite imagery for offline terrain reference in the field.

## Spatial Data Engineering Workflow

1. **Land Designation Filtering & Regulatory Classification:** Filtered provincial land layers based on Nova Scotia's *Wilderness Areas Protection Act* and hunting regulations—retaining accessible **Crown Land** and **Wilderness Areas** (where non-motorized, walk-in hunting is permitted; **no ATVs/OHVs**), while strictly excluding prohibited zones such as **Provincial Parks**, **Nature Reserves**, and **National Parks**, as well as sub-acre sliver polygons.
2. **Safety Setback Modeling:** Generated dissolved exclusion buffers around residential structures, schools, and road networks from Nova Scotia Topographic Database (NSTDB) layers, then executed spatial `Erase` operations to carve out compliant hunting zones.
3. **Regional Zoning & Geometry Optimization:** Intersected compliant hunting polygons with Nova Scotia's 12 Deer Management Zones, aggregated them into three regional packs (**Western**, **Central/Eastern Mainland**, and **Cape Breton**) using `Dissolve`, and applied `Simplify Polygon` tolerances (80 m) to keep file sizes lightweight for fast mobile rendering.

## Data Sources & Legal Disclaimer

* **Data Sources:** Nova Scotia Open Data (Crown Land, Protected Areas, NSTDB Buildings & Structures, Nova Scotia Road Network, Deer Management Zones).
* **Author:** Phil Fei Han
* **Disclaimer:** *This dataset is provided strictly for educational, GIS portfolio, and trip-planning purposes. Boundaries and safety setbacks are derived from public open data and may not reflect recent land transfers, private leases, weapon-specific discharge rules, or temporary closures. Note that Wilderness Areas strictly prohibit motorized vehicles (ATVs/snowmobiles) off designated routes. Always verify current seasonal regulations, antlerless draw quotas, legal setback distances, and posted signage in the official **Nova Scotia Hunting & Furharvesting Summary** before hunting.*
