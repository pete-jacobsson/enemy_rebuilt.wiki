# Topographic basis

## Philosophy: Bottom-Up Simulation
Instead of painting terrain features, we simulate the geological history of the Empire layer-by-layer. 
Final topography is the sum of accumulation, uplift, and erosion events.

## Chronostratigraphy

| Age | Geological Event | Simulation / Modelling Process |
| :--- | :--- | :--- |
| **500 MA** | **The Primordial Seabed** | **Initialization:** Flat base map (-50m). |
| **400 MA** | **OE3: The Ancient Roots** | **Orogeny:** Moderate uplift, E-W axis (South/Kislev).<br>**Erosion:** Heavy Thermal decay (Time Compression). |
| **300 MA** | **OE2: The Collision** | **Orogeny:** High uplift, N-S axis (Middle Mtns).<br>**Subsidence:** Talabec Trench formation. |
| **200 MA** | **OE1: The Great Walls** | **Orogeny:** Max uplift, N-S axis (Grey/World's Edge Mtns).<br>**Metamorphism:** Hardening of core zones.<br>**Trap:** Enclosure of the Southern Basin. |
| **100 MA** | **The Black Water Event** | **Impact:** Crater generation (only). No glaciation yet. |
| **2.5 MA** | **The Great Glaciation** | **Climate:** Ice Sheet advances to Talabec Line.<br>**Accumulation:** Southern Basin fills (Paleo-Lake). |
| **0.05 MA** | **The Altdorf Breach** | **Hydrology:** Lake drains, cutting the gap and dumping the Wasteland Delta. |
| **0.01 MA** | **The Great Melt (Holocene)** | **Scouring:** Ice retreat strips the North (Mass Transfer).<br>**Rebound:** Isostatic uplift of the North.<br>**Deposition:** Loess (from Scour) deposited in South/Kislev. |



## Strategy: The "Coarse-Sim / Fine-Skin" Pipeline

### The Challenge
Our target output for socio-economic modelling is a high-resolution raster (**100m per pixel**), covering a 2000km x 1300km area.
* **Target Size:** 20,000 x 13,000 pixels (~260 Megapixels).
* **Compute Constraint:** A simulation of this magnitude requires storing dozens of Float32 arrays (Elevation, Sediment, Water Flux, Lithology, Hardness, etc.) simultaneously. This would require ~64GB+ of RAM, exceeding the 16GB hardware limit. Furthermore, hydraulic erosion on 260 million pixels would take days per iteration.

### The Solution: 500m Simulation Grid
We decouple the **Geophysical Simulation** from the **Texturing Phase**.

#### 1. The Simulation Tier (500m)
* **Resolution:** 500 meters per pixel.
* **Grid Size:** 4000 x 2600 pixels (~10.4 Megapixels).
* **Memory Footprint:** ~40MB per array. A full simulation stack fits comfortably in <2GB RAM.
* **Why 500m?**
    * **Feature Fidelity:** The smallest necessary feature is a river gorge (e.g., Altdorf Breach). A major gorge is ~1km wide. At 500m, this is represented by 2 pixels, which is the mathematical minimum required for a flow agent to pass through without being blocked by aliasing.
    * **Iteration Speed:** Enables "Hyper-Erosion" timesteps to run in minutes, allowing for rapid tuning of the geological history.

#### 2. The Upscaling Tier (Bicubic)
Once the "Bottom-Up" simulation (Epochs 500MA - 0.01MA) is complete, we upscale the result to the target 100m resolution.
* **Algorithm:** **Bicubic Interpolation** (`cv2.INTER_CUBIC` or equivalent).
* **Rationale:** Unlike Linear interpolation (which creates sharp "diamond" artifacts at vertices), Bicubic considers the 16 nearest neighbors to calculate a smooth curve. This preserves the continuous slope derivatives necessary for hydro-analysis.

#### 3. The Detailing Tier (100m)
* **Context:** The upscaled map will be smooth but "waxy" (lacking high-frequency roughness).
* **Action:** We apply the **Phase 4 "Surface Geology" Noise** (Bedrock + Skin) at this stage.
    * *Note:* We do **not** simulate hydraulic erosion on the 100m grid. We simulate it on the 500m grid to define the shape, then apply fractal noise on the 100m grid to define the texture.

### Pipeline Summary

| Stage | Action | Resolution | Goal |
| :--- | :--- | :--- | :--- |
| **1. Orogeny & Erosion** | Physics Simulation | **500m** | Define Massifs, Valleys, and Flow. |
| **2. Upscale** | Bicubic Interpolation | **100m** | Smooth expansion to target size. |
| **3. Texturing** | Phase 4 Noise Layers | **100m** | Add rock texture and soil grain. |




## Key movements and corresponding Python classes


## Class: `PrimordialSeabed`
**Role:** Initialization / Base Canvas
**Epoch:** 500 MA

### Concept
Before any orogeny, the Empire was a shallow continental shelf. We cannot start with a flat zero-plane because nature abhors perfect flatness. We need a "noisy base" that provides slight variations for future erosion and sediment to react to.

### Algorithm
1.  **Canvas Initialization:** Create a `Float32` array filled with a base value of **-50.0m** (Shallow Shelf Depth).
2.  **Spectral Noise:** Apply low-frequency, low-amplitude Perlin/Simplex noise.
    * *Scale:* Very Broad (~200km wavelength).
    * *Amplitude:* +/- 20m.
3.  **The Continental Slope:** Apply a gentle gradient bias if needed (e.g., deeper towards the Ocean in the North/West).

### Inputs
* `shape`: Dimensions of the map.
* `base_depth`: -50.0m.

### Outputs
* `elevation_map`: The starting state for the simulation.




## Class: `VectorOrogeny`
**Role:** Mountain Building (OE1, OE2, OE3)
**Epochs:** 400 MA - 200 MA

### Concept
Generates mountain ranges not by painting noise, but by simulating the buckling of crust along specific fault lines (Vectors). It uses the "Fold Belt" logic rather than dendritic branching to create parallel, *en echelon* ridges typical of collision zones.

### Algorithm (Vector-to-Voxel)
1.  **Skeletonization:** Input a `LineString` representing the primary tectonic axis.
2.  **Fold Belt Generation:**
    * Generate parallel "sub-ridges" offset from the axis.
    * Apply **Domain Warping** to these vectors using the *River Warp Field* (Phase 3 artifact) and low-freq noise. This bends the straight lines into organic, gnarled spines that flow around rigid blocks (or future river paths).
3.  **Rasterization (The Uplift):**
    * "Burn" these vectors into the heightmap.
    * Use a `Witch of Agnesi` or Gaussian curve for the cross-section.
    * **Accumulate Height:** Where ridges cross or bundle, height adds up, creating massifs.
4.  **Metamorphic Imprinting:**
    * Update the global `Lithology_Map`.
    * **Logic:** `New_Hardness = Max(Current_Hardness, Base_Hardness + (Uplift_Normalized * 0.8))`
    * *Effect:* * **Valleys/Foothills:** Remain Sedimentary (Hardness ~0.3).
        * **Peaks:** Become Crystalline (Hardness ~0.95).
    * *Result:* Subsequent erosion will strip the soft foothills, leaving isolated, sharp granite peaks rising from rolling terrain.
5.  **Lithological Sensitivity:**
    * Check the `LithologyMap`. If a ridge crosses "Soft Rock" (e.g., a pre-existing river fault), reduce uplift amplitude by 50% to create a natural saddle/pass.
6.  **Hardening Gradient:**
    * `Core_Zone` (0-5km): Hardness = 1.0 (Granite/Gneiss). *Game: Gold/Gromril.*
    * `Contact_Zone` (5-15km): Hardness = 0.7 (Metamorphosed Sedimentary / Slate / Marble). *Game: Silver/Lead/Copper.*
    * `Distal_Zone` (>15km): Hardness = Base_Lithology (Sedimentary). *Game: Coal/Iron/Stone.*


## Input: `orogeny_axes.gpkg`
**Role:** The Tectonic Skeleton
**Source:** Manual QGIS Authoring

### Concept
This vector file defines the "bones" of the terrain. The simulation iterates through these features, groups them by `oe_epoch`, and feeding them into the corresponding `VectorOrogeny` process.

### Authoring Guide
1.  **Geometry:** Draw **LineStrings**.
    * *Straight Lines:* Best for major ranges (the Warp engine will bend them).
    * *Gently Curved:* Good for arcs (like the World's Edge Mountains).
    * *Don't try to draw individual peaks.* Draw the *axis* of the range.
2.  **Layer Attributes (Schema):**
    * `oe_epoch` (Int):
        * **3 (400MA):** Ancient Roots. Will be heavily eroded. Draw these in the South and Kislev to create the "underlying texture."
        * **2 (300MA):** Middle Mountains / Shield. High uplift but rounded by glaciers later.
        * **1 (200MA):** Grey / Black / World's Edge. The highest, sharpest peaks.
    * `amplitude` (Float): Vertical scale. 1.0 = ~3000m uplift.
    * `width_km` (Float): The lateral influence. A "bell curve" of uplift extends this far from the line.

### Processing Logic
When `VectorOrogeny` ingests a line:
1.  **Resampling:** The line is discretized into points (e.g., every 500m).
2.  **Warping:** The points are displaced by the `Global_Warp_Field` (Rivers) and `Perlin_Warp` (Noise).
3.  **Rasterization:** The line is "brushed" onto the heightmap using the `width_km` as the brush radius and `amplitude` as the intensity.



### Inputs
* `axis_vector`: Geometry of the mountain chain.
* `warp_field`: The global coordinate distortion map.
* `lithology_map`: Hardness modifiers.
* `age_factor`: Older mountains (OE3) get generated with lower amplitude/broader width than young ones (OE1).

### Integration
Adds to the global `elevation_map`.


## Class: `ThermalEroder`
**Role:** The Time Accelerator
**Epochs:** Continuous (Heavy on OE3/OE2)



### Concept
Simulating hydraulic erosion for 300 million years is computationally impossible. Thermal Erosion (Talus/Scree diffusion) acts as a "Time Compression" algorithm. It simulates the mechanical breakdown of rock into piles of scree, smoothing sharp peaks and filling valleys without needing water physics.

### Algorithm
1.  **Critical Angle Analysis:** For every pixel, compare slope to the `Talus_Angle` (e.g., 30-40 degrees).
2.  **Mass Transport:**
    * If slope > angle, move material from the center pixel to the lowest neighbor.
    * Repeat iteratively.
3.  **Material Differentiation (The "Skin"):**
    * Track the moved material as "Sediment" vs "Bedrock".
    * *Bedrock* is hard; *Sediment* (the resulting scree slope) is soft for future hydraulic erosion.

### Inputs
* `iterations`: High count for OE3 (melted look), Low count for OE1 (jagged look).
* `talus_angle`: The repose angle of the rock.

### Integration
Modifies `elevation_map` in-place.





## Class: `LithologyManager`
**Role:** Material Properties / The "Sugar Sea"
**Epochs:** Global Constraint

### Concept
Instead of masking height explicitly (which creates cliffs), we mask **Erodibility**. This allows the simulation to "discover" features. We define the Sea of Claws not as a hole, but as "Sugar" (highly erodible rock). We define ancient river paths as "Fracture Zones" (weak rock).

### Algorithm
1.  **Map Initialization:** Create a `hardness_map` (Float 0.0 - 1.0). Default = 1.0 (Granite).
2.  **The Sugar Sea:**
    * Rasterize the `Sea_Polygon`.
    * Set `hardness` = 0.05 inside the polygon.
3.  **Fracture Zones:**
    * Rasterize `River_Vectors` with a buffer.
    * Set `hardness` = 0.2 along these paths.
4.  **Usage:**
    * This map is passed to *all* erosion classes.
    * Erosion Rate = `Base_Rate * (1.0 / Hardness)`.

### Integration
Provides the `lithology_map` artifact used by Orogeny and Erosion engines.



## Class: `HydraulicBreachEvent`
**Role:** Catastrophic Drainage / The "Altdorf Gap"
**Epoch:** 0.05 MA

### Concept
Simulates the catastrophic emptying of the Southern Paleo-Lake. To avoid the "lightning bolt" look of standard lowest-path algorithms, this engine uses **Inertia-Weighted Crawlers**.

The floodwaters of the breach possessed immense kinetic energy. They didn't turn 90 degrees instantly to follow a minor noise depression; they barreled over obstacles, carving wide, sweeping curves. This approach creates the realistic, high-amplitude meanders of the Reik Gorge.

### Algorithm (Inertia Crawlers)
1.  **Initialization:** Spawn a swarm of "Flood Agents" at the Breach Point (North of Reik-Stir confluence).
2.  **The Movement Loop:**
    * For each step, calculate the local `Gradient_Vector` (Steepest descent).
    * Retrieve the agent's `Previous_Vector` (Momentum).
    * **Weighted Decision:** `New_Vector = Normalize((Gradient_Vector * 0.3) + (Previous_Vector * 0.7))`.
    * *Effect:* The water "wants" to go downhill, but its momentum forces it to take wide turns rather than sharp zags.
3.  **The Carve (Incision):**
    * At each step, apply a **Bell-Curve Erosion Brush** to the terrain.
    * **Centrifugal Force:** Erode the *outer bank* of the curve more aggressively than the inner bank, naturally widening the canyon at bends.
4.  **The Dump (Wasteland Delta):**
    * When agents reach the Base Level (-50m/Sea), they switch to **Deposition Mode**.
    * They fan out (reduce Inertia) and deposit their accumulated sediment payload, building the flat, marshy fan of the Marienburg/Wasteland delta.

### Inputs
* `breach_coords`: (x,y).
* `inertia_factor`: (0.0 - 1.0). High values = Straighter, stiffer path. Low values = Follows terrain noise.
* `erosion_width`: Width of the canyon floor.

### Integration
Drastically modifies `elevation_map` locally (Incision in Reikland, Deposition in Wasteland).




## Class: `GlacialScour`
**Role:** The Ice Sheet (OE2 Modification)
**Epoch:** 0.01 MA

### Concept
The ice sheet didn't just sit there; it flowed. It acted like huge sandpaper, stripping height from the North (The Shield) and creating U-shaped valleys.

### Algorithm
1.  **Masking:** Define the `Ice_Limit_Latitude`.
2.  **The Plane:** Calculate a "Glacial Plane" (a tilted ceiling descending from the pole).
3.  **The Scour:**
    * For pixels North of the limit:
    * `New_Height = Minimum(Current_Height, Glacial_Plane)`.
    * *Effect:* Shears off any peaks that stick up too high, creating the "Plateau/Shield" look, while leaving valleys alone.
4.  **Ruggedness Dampening:** Apply a local smoothing filter to represent the grinding action, turning jagged OE2 peaks into rounded knolls.
5.  **The Harvest (Mass Conservation):**
    * `Total_Sediment_Harvested += Sum(Removed_Volume_Per_Pixel)`.
    * Store this value in the `Global_Sediment_Budget`.

### Inputs
* `ice_limit_mask`.
* `scour_depth`.

### Integration
Subtractive modification to `elevation_map`.



## Class: `AeolianTransport`
**Role:** Loess & Soil Distribution
**Epoch:** 0.01 MA (Post-Glacial)

### Concept
Simulates wind-blown dust settling to form the fertile soils of Kislev and the Empire's South. This is an **additive** process that smoothes terrain.

### Algorithm
1.  **Source & Sink:**
    * *Source:* The Scoured North (Conceptually).
    * *Sink 1 (Kislev):* West-to-East Vector (Westerlies).
    * *Sink 2 (South):* North-to-South Vector (Katabatic).
2.  **Deposition Logic (The Snowdrift):**
    * Calculate **Wind Shadow**. If a pixel is "behind" a ridge relative to the wind vector, it accumulates sediment.
    * *Kislev:* Broad accumulation across the flat basin.
    * *South:* Accumulation banked against the Northern slopes of the Grey/Black Mountains.
3.  **Smoothing:**
    * Add material based on the mask.
    * Run a quick Thermal Erosion pass on the *new material only* to ensure it settles into natural slopes (The "Rolling Hills" look).
4.  **The Distribution:**
    * `Deposition_Height_Per_Pixel = (Global_Sediment_Budget * Pixel_Weight) / Pixel_Area`.
    * Add this height to the `elevation_map`.
    * Update `sediment_depth_map`.

### Inputs
* `wind_vector`: Direction of transport.
* `deposition_map`: Where the dust lands.

### Integration
Additive modification to `elevation_map`.



## Class: `TectonicSubsidence`
**Role:** The Talabec Graben & Lake Bowls
**Epochs:** 300 MA (OE2) / Continuous

### Concept
Simulates the sinking of crust. Essential for creating the **Talabec Trench** (subduction zone) and ensuring **Lakes** are actually depressions.

### Algorithm
1.  **The Graben (Trench):**
    * Input a `Suture_Line` (The fault between North and South plates).
    * Apply a **Gaussian Depression** along this line.
    * *Result:* The ground sinks, creating the path for the River Talabec.
2.  **Lake Enforcers:**
    * Input `Lake_Polygons`.
    * Apply a local depression (inverted bowl) at these coordinates.
    * *Constraint:* Ensure the rim of the bowl allows for an outflow (river exit).
3.  **Isostatic Rebound (Optional):**
    * Apply a slight N-S tilt to the North to simulate the crust bouncing back after the ice weight was removed.

### Inputs
* `suture_vectors`.
* `lake_masks`.

### Integration
Vertical modification (subtraction) of `elevation_map`.


## Class: `RiverNetworkGenerator`
**Role:** Hydro-Conditioning / The "Fracture Map"
**Epoch:** Pre-Simulation (Initialization)

### Concept
Rivers are not just water; they are structural weaknesses. Before we run any physics, we grow a complete fractal river network from the canonical "Major Rivers" vectors. We then burn this network into the Lithology Map as "Fault Zones" (Soft Rock). This guides the future erosion engine to carve valleys exactly where we want them.

### Algorithm
1.  **Ingestion:** Load the `Canonical_River_Vectors` (The main arteries).
2.  **Fractal Growth (Tributaries):**
    * Iterate through main segments.
    * Spawn **Tributary Branches** using a Space Colonization or L-System algorithm.
    * *Constraint:* Branches grow *away* from expected high ground (OE1/OE2 axes) or are guided by a coarse noise gradient.
3.  **Hydro-Conditioning (The Burn):**
    * Rasterize the full network (Canon + Tributaries) into a `Fracture_Mask`.
    * **Width Bias:** Main rivers get wide soft zones (e.g., 2km wide). Tributaries get narrow cracks (250m).
    * **Hardness Override:** Set `Lithology_Map` pixels under the mask to **0.1 (Fractured/Soft)**.

### Inputs
* `canonical_vectors`
* `lithology_map`

### Integration
Does *not* change height. Strictly prepares the `lithology_map` to "bait" the erosion engine.



## Class: `EmergentLakeManager`
**Role:** Water Retention & Hydraulic Resolution
**Epochs:** Multi-Stage (Runs post-Orogeny, post-Scour, and post-Erosion)

### Concept
In a Bottom-Up simulation, we don't "paint" lakes. We create the conditions for them (depressions) and then simulate water filling them. This class manages the three distinct geological mechanisms that trap water in the Empire, ensuring the final map contains realistic, non-canonical water bodies that align with the history.

### Mechanism 1: Tectonic Impoundment (The "Alpine Tarns")
**Epoch:** Post-OE1/OE2 (200 MA)
* **Context:** Mountains rise across river paths. If the river is small (Tributary), the mountain wins, blocking the valley.
* **Algorithm:**
    1.  **Intersection Scan:** Compare `New_Ridge_Mask` (from Orogeny) against `River_Network_Vectors`.
    2.  **The Conflict:** Identify intersection points where `Stream_Order < 3` (Minor Tributaries).
    3.  **The Dam:** At these coords, the terrain has already raised (Orogeny).
    4.  **The Pool:** Identify the immediate upstream pixels. Apply a `Depression_Bias` to "sink" them slightly, ensuring they form a closed local basin.
    5.  **Result:** When the rainfall simulation runs, these pockets fill to form high-altitude tarns.

### Mechanism 2: Glacial Kettles (The "Sour Moors")
**Epoch:** During Glacial Scour (0.01 MA)
* **Context:** As the ice sheet retreats from the North (Zone 2), huge blocks of ice break off and are buried in sediment. When they melt, they leave steep-sided holes.
* **Algorithm:**
    1.  **Target Zone:** Select pixels where `Glacial_Mask == True` AND `Slope < 5 degrees` (Flat Shield/Tundra).
    2.  **Ice Block Scatter:** Use a `Cellular_Noise` variant to place scattered circular depressions.
    3.  **Depth Profile:** Carve these 5-20m deep with steep sides.
    4.  **Result:** Creates the "Swiss Cheese" landscape of the Northern Wastes.

### Mechanism 3: Oxbows & Cutoffs (The "Dead Arms")
**Epoch:** Post-Hydraulic Erosion (Recent)
* **Context:** Rivers wander. The `Lithology_Map` defined a wide "Soft Zone" for the river, but the actual erosion agent carved a specific, meandering trench within that zone. The parts of the soft zone *not* used by the current flow are abandoned channels.
* **Algorithm:**
    1.  **Analysis:** Compare the `Lithology_Soft_Zone` (Potential Path) against the final `Accumulation_Map` (Actual Flow).
    2.  **Identification:** Find contiguous "Soft" pixels that are *below* the local water table but *disconnected* from the main flow vector.
    3.  **Flooding:** Mark these pixels as `Standing_Water`.
    4.  **Result:** C-shaped lakes and wetlands flanking the major rivers in the South.

### Inputs
* `elevation_map`
* `lithology_map`
* `river_network_vectors`
* `glacial_mask`

### Outputs
* `standing_water_mask`: A boolean map of all emergent lakes.
* Updates to `elevation_map` (Digging the kettles/dams).


## Class: `SurfaceGeologyClassifier`
**Role:** The Interpreter
**Epoch:** Final Post-Process

### Concept
The simulation calculates physical height and material depth. This class translates those abstract values into usable "Game Data" layers: **Porosity** (Drainage) and **Nutrients** (Fertility). It works by sampling the vertical stratigraphic column at every pixel.

### The Logic Layers

#### 1. Porosity Map (Drainage Quality)
*Scale: 0.0 (Swamp/Clay) to 1.0 (Sand/Karst)*

* **Factor A: Bedrock Permeability** (Base Layer)
    * *Granite (North/OE2):* 0.05 (Impermeable).
    * *Sedimentary (South/OE3):* 0.4 (Moderate).
    * *Limestone (Kislev):* 0.8 (Porous).
* **Factor B: Soil Texture** (Surface Layer)
    * *Glacial Till (North):* -0.2 modifier (Heavy Clay/Compaction).
    * *Loess (Kislev/South):* +0.3 modifier (Silt/Porous).
    * *River Alluvium:* +0.1 modifier.
* **Factor C: Slope** (Topography)
    * *Steep:* Increases effective drainage (Runoff).
    * *Flat:* Decreases effective drainage (Pooling).
* **Calculation:** `Final_Porosity = Clamp(Bedrock_Base + Soil_Mod + Slope_Mod)`

#### 2. Nutrient Map (Fertility)
*Scale: 0.0 (Barren) to 1.0 (Black Earth)*

* **Factor A: Parent Material**
    * *Felsic Rock (Granite):* 0.2 (Acidic/Sterile).
    * *Calcareous Rock (Limestone):* 0.6 (Basic/Active).
    * *Sandstone/Mudstone:* 0.4.
* **Factor B: Deposition History** (The "Gold Dust")
    * *Scoured (Zero Sediment):* Force value to Bedrock score (usually poor).
    * *Loess Depth > 2m:* Set Nutrient = 0.95 (Super-Fertile).
    * *Paleo-Lake Sediment:* Set Nutrient = 0.7 (Rich Silt).
    * *Wasteland Delta:* Set Nutrient = 0.6 (Organic but waterlogged).
* **Calculation:** `Final_Nutrients = Blend(Parent_Material, Deposition_Score, Blend_Factor=Sediment_Depth)`

### Emergent Classification Examples
* **The Sour Moors (North):**
    * *Lithology:* Granite (Low Porosity).
    * *History:* Scoured + Kettles.
    * *Result:* **Waterlogged (Porosity 0.1) & Sterile (Nutrients 0.2).**
* **The Reikland (South):**
    * *Lithology:* Sedimentary (Med Porosity).
    * *History:* Paleo-Lake Silt + Katabatic Loess.
    * *Result:* **Well-Drained (Porosity 0.6) & Rich (Nutrients 0.9).**
* **The Wasteland (Delta):**
    * *Lithology:* Deep Sediment.
    * *History:* Delta Dump + Flat Slope.
    * *Result:* **Rich (Nutrients 0.7) but Swamped (Porosity 0.1 due to slope).**

### Inputs
* `lithology_map` (Bedrock Type ID)
* `sediment_depth_map` (Float meters)
* `aeolian_mask` (Boolean/Float presence of Loess)
* `glacial_scour_mask` (Boolean)
* `slope_map` (Derived from Elevation)

### Outputs
* `porosity_layer`
* `nutrient_layer`


## Class: `IsostaticRebound`
**Role:** Crustal Relaxation
**Epoch:** 0.01 MA (Post-Glacial)

### Concept
When the massive weight of the 2km-thick ice sheet melts, the Earth's crust "bounces back" (uplifts). Since the ice was localized to the North, this rebound creates a **Tilting Effect**, raising the North relative to the South.

### Algorithm
1.  **Pivot Definition:** Identify the `Hinge_Line` (approx. the Talabec/Ice Limit latitude).
2.  **Gradient Calculation:**
    * Create a gradient mask that is 0.0 at the Hinge Line and 1.0 at the Northern Map Edge (Norsca).
3.  **The Uplift:**
    * `New_Height = Current_Height + (Gradient_Mask * Rebound_Amplitude)`.
    * *Rebound_Amplitude* is typically 50-150m.
4.  **Drainage Consequence:**
    * This tilt is crucial for the **Taal vs. Urskoy** drainage divide. It forces water in the Middle Mountains to flow South (into the Talabec) or East (into Kislev) rather than pooling in the North.

### Inputs
* `ice_limit_latitude`
* `rebound_amplitude` (e.g., 100m)

### Integration
Additive modification to `elevation_map`.



## Class: `ActiveSimulationMask`
**Role:** Optimization & Data Integrity
**Epoch:** Initialization (Pre-500 MA)

### Concept
Manages the active computational domain. It ingests a manually authored "Bounds" polygon to distinguish between the Active Simulation, the Boundary Sinks, and the Ignored Void. It also repairs input artifacts (Georeferencing gaps).

### The Zones
1.  **Active Zone (1):** Inside the manual polygon. Full physics enabled.
2.  **Sink/Buffer Zone (2):** A generated 10-20px ring around the edge of the Active Zone.
    * *Hydrology:* Acts as an infinite drain (Water/Sediment deleted).
    * *Thermodynamics:* Acts as a static buttress (Receives talus, does not erode).
3.  **Dead Zone (0):** Outside the polygon. Skipped by all loops.

### The Healer (Artifact Repair)
* **Problem:** Georeferencing often leaves wedge-shaped `NaN` gaps at the edges of rasters (e.g., the Kislev border).
* **Algorithm:**
    1.  intersect `Active_Polygon` with `Base_DEM`.
    2.  Identify pixels that are `NaN` but should be Active.
    3.  **Inpaint:** Fill these holes using `scipy.ndimage.distance_transform_edt` (Nearest Neighbor search).
    4.  *Result:* A watertight mesh with no holes to crash the erosion agents.

### Inputs
* `simulation_bounds_poly` (Vector / QGIS Layer).
* `base_dem` (The 500 MA canvas).

### Outputs
* `active_mask` (Bool): For loop control.
* `sink_mask` (Bool): For boundary conditions.
* `healed_dem`: The watertight elevation map.



## Plan overview

```
+-----------------------------------------------------------------------+
|                       SYSTEM ARCHITECTURE                             |
|              "Bottom-Up" Geological Simulation Pipeline               |
+-----------------------------------------------------------------------+

[ STATIC INPUTS ]
   |
   +-- Vectors: Canonical Rivers
   +-- Vectors: Sea Polygon
   +-- Vectors: Canonical Lakes
   +-- Vectors: Political Boundaries
   +-- Config: Orogeny Axes
   |
   V
+-----------------------------------------------------------------------+
| EPOCH 1: INITIALIZATION (500 MA)                                      |
+-----------------------------------------------------------------------+
   |
   +-- Process: ActiveSimulationMask
   |      |-> Artifact: Active/Void Mask
   |
   +-- Process: PrimordialSeabed
   |      |-> Artifact: Base Elevation (-50m)
   |
   +-- Process: OrogenySpineGenerator (NEW)
   |      |-> Input: Raw Tectonic Axes (oe1, oe2, oe3)
   |      |-> Action: Generates Fractal Spines & Orthogonal Spurs
   |      |-> Rationale: Defines the "Invisible Walls" of future mountains
   |      |-> Artifact: Vector Skeleton (Future Ridge Network)
   |
   +-- Process: RiverNetworkGenerator (Antecedent / Ghost Terrain)
   |      |-> Input: Vector Skeleton (from above)
   |      |-> Action: Builds "Ghost Potential" Field (Ridges = High Cost)
   |      |-> Action: Simulates Droplet Flow (Gradient Descent)
   |      |-> Rationale: Rivers find valleys *before* uplift occurs
   |      |-> Artifact: Fracture Mask (River Paths)
   |
   +-- Process: LithologyManager (Material Setup)
   |      |-> Input: Vectors_Sea
   |      |-> Action: Sets Sea Zone Hardness = 0.05 ("Sugar")
   |      |-> Input: Fracture Mask (Rivers)
   |      |-> Action: Sets River Zone Hardness = 0.1 (Soft Faults)
   |      |-> Input: Vector Skeleton (Ridges)
   |      |-> Action: Sets Ridge Zone Hardness = 0.9 (Hard Roots)
   |      |-> Artifact: Global Lithology Map (Ready for Erosion)
   |
   V
+-----------------------------------------------------------------------+
| EPOCH 2: OROGENY (400 MA - 200 MA)                                    |
+-----------------------------------------------------------------------+
   |
   +-- Process: VectorOrogeny (OE3 - Ancient Roots)
   |     |-> Context: 400 MA (Oldest Features)
   |
   +-- Process: ThermalEroder (Cycle 1)
   |     |-> Action: Aggressive weathering of OE3
   |
   +-- Process: VectorOrogeny (OE2 - Collision)
   |
   +-- Process: TectonicSubsidence (Talabec Graben)
   |     |-> Action: Sinks the trench between OE2 plates
   |
   +-- Process: ThermalEroder (Cycle 2)
   |     |-> Action: Weathering of OE2 (Moderate)
   |     |-> Action: Further decay of OE3 (Heavy)
   |
   +-- Process: VectorOrogeny (OE1 - Great Walls)
   |     |-> Context: 200 MA (Youngest Features)
   |     |-> Action: Metamorphic Halo (Hardening)
   |
   +-- Process: ThermalEroder (Cycle 3)
   |     |-> Action: Initial smoothing of OE1 (Light)
   |     |-> Constraint: Sea Polygon = Infinite Sink
   |
   +-- Process: TectonicSubsidence (Canonical Lakes)
         |-> Input: Vectors_Canonical_Lakes
         |-> Action: Enforces deep "Bowls" at lake coordinates
         |-> Rationale: Ensures lakes exist even if uplift occurred there
   |
   +-- FInal Artifact: pre-glaciation DEM.
   |
   V
+-----------------------------------------------------------------------+
| EPOCH 3: GLACIATION (2.5 MA)                                          |
+-----------------------------------------------------------------------+
   |
   +-- Process: GlacialScour
   |     |-> Action: Harvests Mass from North
   |     |-> Artifact: Global Sediment Budget
   |
   +-- Process: EmergentLakeManager (Mechanism: Kettles)
   |
   V
+-----------------------------------------------------------------------+
| EPOCH 4: CATASTROPHE (0.05 MA)                                        |
+-----------------------------------------------------------------------+
   |
   +-- Process: HydraulicBreachEvent (Altdorf Gap)
   |
   +-- Process: Inertia Crawlers
         |-> Constraint: Sea Polygon
         |-> Action: Carves Meandering Gorges
         |-> Action: Dumps Wasteland Delta
         |-> Artifact: Post-Breach Topography
   |
   V
+-----------------------------------------------------------------------+
| EPOCH 5: RECENT HISTORY (0.01 MA / Holocene)                          |
+-----------------------------------------------------------------------+
   |
   +-- Process: IsostaticRebound
   |     |-> Action: Tilts North Upwards
   |
   +-- Process: AeolianTransport
   |     |-> Input: Global Sediment Budget
   |     |-> Action: Deposits Loess in South & Kislev
   |
   +-- Process: EmergentLakeManager (Mechanism: Oxbows)
         |-> Artifact: Final 500m DEM
   |
   V
+-----------------------------------------------------------------------+
| POST-PROCESSING & UPSCALING                                           |
+-----------------------------------------------------------------------+
   |
   +-- Process: Bicubic Upscale (5x) -> 100m Resolution
   |
   +-- Process: Phase 4 Surface Noise (Texture/Skinning)
   |     |-> Artifact: Final 100m DEM
   |
   +-- Process: SurfaceGeologyClassifier
         |-> Inputs: Lithology, Sediment Depth, Slope
         |-> Artifact: Porosity Map (Drainage)
         |-> Artifact: Nutrient Map (Fertility)
```

