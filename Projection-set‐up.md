# Custom CRS Setup for WFRP (2x Surface Area)

### Context
This project uses a custom Coordinate Reference System (CRS) to represent the Warhammer Fantasy Roleplay (WFRP) world. 
* **Base Model:** International 1924 Ellipsoid.
* **Scaling Factor:** Radius × 1.414 (results in 2× Surface Area of Earth).
* **Projection:** Lambert Conformal Conic (LCC), centered on the Old World (Europe).

### Operational Procedure
To ensure proper visualization (Conical) and correct distance measurement (~1300km London-Berlin) without errors, follow this exact loading order:

1. **Layer CRS:** When loading standard Earth data (e.g., Natural Earth, OpenStreetMap), ensure the **Layer CRS** is set to **EPSG:4326 (WGS 84)**. *Do not "lie" to QGIS by assigning the custom CRS to the layer itself.*
2. **Project CRS:** Set the **Project CRS** (bottom right corner) to the custom definition **`wfrp_lambert_conical_europe`**.
3. **Measurement Settings (Crucial):** * Go to **Project > Properties > General**.
    * Under **Measurements**, set **Ellipsoid** to `None / Planimetric`.
    * *Reasoning:* The projection engine cannot calculate Geodesic curves between two different planetary bodies (Earth vs. WFRP World). Setting this to "Planimetric" forces QGIS to measure the calculated Cartesian meters on the map canvas, which are already scaled correctly by our projection.

### CRS Definition (WKT)
Copy the following block into **Settings > Custom Projections**.

**Name:** `wfrp_lambert_conical_europe`  
**Format:** WKT (Bound CRS)

```text
BOUNDCRS[
    SOURCECRS[
        PROJCRS["WFRP_Big_World_Lambert",
            BASEGEOGCRS["WFRP_Big_Datum",
                DATUM["WFRP_Big_Datum",
                    ELLIPSOID["International_1924_Scaled_x1.414",9020404.57,297,
                        LENGTHUNIT["metre",1]]],
                PRIMEM["Greenwich",0,
                    ANGLEUNIT["degree",0.0174532925199433]]],
            CONVERSION["Europe_Lambert_Conformal_Conic",
                METHOD["Lambert Conic Conformal (2SP)",
                    ID["EPSG",9802]],
                PARAMETER["Latitude of false origin",30,
                    ANGLEUNIT["degree",0.0174532925199433],
                    ID["EPSG",8821]],
                PARAMETER["Longitude of false origin",10,
                    ANGLEUNIT["degree",0.0174532925199433],
                    ID["EPSG",8822]],
                PARAMETER["Latitude of 1st standard parallel",43,
                    ANGLEUNIT["degree",0.0174532925199433],
                    ID["EPSG",8823]],
                PARAMETER["Latitude of 2nd standard parallel",62,
                    ANGLEUNIT["degree",0.0174532925199433],
                    ID["EPSG",8824]],
                PARAMETER["Easting at false origin",0,
                    LENGTHUNIT["metre",1],
                    ID["EPSG",8826]],
                PARAMETER["Northing at false origin",0,
                    LENGTHUNIT["metre",1],
                    ID["EPSG",8827]]],
            CS[Cartesian,2],
                AXIS["(E)",east,
                    ORDER[1],
                    LENGTHUNIT["metre",1]],
                AXIS["(N)",north,
                    ORDER[2],
                    LENGTHUNIT["metre",1]],
            USAGE[
                SCOPE["Fantasy Mapping"],
                AREA["The Old World"],
                BBOX[34,-30,85,50]]]],
    TARGETCRS[
        GEOGCRS["WGS 84",
            DATUM["World Geodetic System 1984",
                ELLIPSOID["WGS 84",6378137,298.257223563,
                    LENGTHUNIT["metre",1]]],
            PRIMEM["Greenwich",0,
                ANGLEUNIT["degree",0.0174532925199433]],
            CS[ellipsoidal,2],
                AXIS["geodetic latitude (Lat)",north,
                    ORDER[1],
                    ANGLEUNIT["degree",0.0174532925199433]],
                AXIS["geodetic longitude (Lon)",east,
                    ORDER[2],
                    ANGLEUNIT["degree",0.0174532925199433]],
            ID["EPSG",4326]]],
    ABRIDGEDTRANSFORMATION["Transformation from WFRP_Big_Datum to WGS84",
        METHOD["Position Vector transformation (geog2D domain)",
            ID["EPSG",9606]],
        PARAMETER["X-axis translation",0,
            ID["EPSG",8605]],
        PARAMETER["Y-axis translation",0,
            ID["EPSG",8606]],
        PARAMETER["Z-axis translation",0,
            ID["EPSG",8607]],
        PARAMETER["X-axis rotation",0,
            ID["EPSG",8608]],
        PARAMETER["Y-axis rotation",0,
            ID["EPSG",8609]],
        PARAMETER["Z-axis rotation",0,
            ID["EPSG",8610]],
        PARAMETER["Scale difference",1,
            ID["EPSG",8611]]]]