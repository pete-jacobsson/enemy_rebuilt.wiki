# Georeferencing the Empire (WFRP 1st Ed)

### Context
With the custom "Big World" CRS established, the next step was to map the physical raster of The Empire (WFRP 1st Edition style) onto this coordinate system. This process anchors the fantasy geography to "Real World" coordinates to allow for interoperability with standard GIS data.

### Methodology
**Tool:** QGIS Georeferencer  
**Input Raster:** `wfrp_empire_physical.jpg`  
**Target CRS:** `USER:100000` (WFRP_Big_World_Lambert)  
**GCP Coordinate System:** `EPSG:4326` (WGS 84 Lat/Lon)

### Ground Control Points (GCPs)
We utilized a "Geometric Fit" strategy rather than a strict "Lore Fit." For example, while Erengard is lore-equivalent to Gdansk, the artistic compression of the map required anchoring it to Szczecin to maintain the correct aspect ratio of the Empire's interior.

| WFRP City | Real World Proxy | Coordinates (WGS84) | Notes |
| :--- | :--- | :--- | :--- |
| **Marienburg** | Amsterdam, NL | `52.3676° N`, `4.9041° E` | Anchors the Reik mouth/Wasteland. |
| **Altdorf** | Mainz, DE | `50.0000° N`, `8.2700° E` | Chosen over Frankfurt for better fit with the river confluence. |
| **Nuln** | Nuremberg, DE | `49.4521° N`, `11.0767° E` | Anchors the southern industrial heartland. |
| **Erengard** | Szczecin, PL | `53.4285° N`, `14.5528° E` | Geometric compromise. Lore equivalent is Gdansk, but using Gdansk distorted the map heavily due to artistic compression of the east. |

### Transformation Choice: Thin Plate Spline vs. Helmert

During the process, two transformation algorithms were tested. We settled on **Thin Plate Spline (TPS)**.

#### 1. The Rejected Option: Helmert
The **Helmert** transformation is a "rigid" transformation. It allows for:
* **Rotation** (Spinning the map)
* **Scaling** (Zooming in/out uniformly)
* **Translation** (Moving X/Y)

*Why it failed:* Helmert maths ($x' = x \cdot \cos(\theta) - y \cdot \sin(\theta) + x_t$) assumes the internal geometry of the source image is perfect. However, hand-drawn fantasy maps rarely adhere to a strict linear scale—artists often compress "boring" travel distances or enlarge important provinces. A Helmert transform left the rivers misaligned and the borders skewed relative to the projection.

#### 2. The Chosen Option: Thin Plate Spline (TPS)
**Thin Plate Spline** is a "rubber sheeting" method. It creates a mathematical surface that passes exactly through the control points and minimizes the "bending energy" between them.

*Why it worked:* TPS allows for local deformation. It effectively "warps" the digital paper, stretching the distance between Altdorf and Nuln slightly differently than the distance between Marienburg and Altdorf to make them fit the grid exactly. This resulted in a map that feels truer to the "look and feel" of WFRP 1st Edition while still conforming to our 2x Earth Scale projection.

### Clipping the map
The georeferenced map cntains plenty of area that we do not need for the project. For the sake of reducing the load as we start building higher res rasters, we need to clip it. The extent in the custom Lambert is:
- W: -635000; N: 4020000, E: 1415000; S: 2700000