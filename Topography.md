# Topographic basis

## Philosophy: Bottom-Up Simulation
Instead of painting terrain features, we simulate the geological history of the Empire layer-by-layer. 
Final topography is the sum of accumulation, uplift, and erosion events.

## The Timeline

| Age | Geological Event | Simulation / Modelling Process |
| :--- | :--- | :--- |
| **500 MA** | **The Primordial Seabed**<br>The Empire is submerged. | **Initialization:**<br>1. Generate flat base map (z=0).<br>2. Apply low-frequency, low-amplitude Perlin noise (Sea floor undulation). |
| **400 MA** | **OE3: The Ancient Roots**<br>Emergence of East-West hills. These are the oldest features, now mostly eroded or buried. | **Step 1: Orogeny OE3**<br>1. Define E-W Vector Axes (Deep South, Kislev Border).<br>2. Generate branching ridges (fractal L-system).<br>3. Rasterize to heightmap (moderate uplift).<br>4. **Heavy Thermal Erosion:** Degrade these features significantly to represent 100MA of wear. |
| **300 MA** | **OE2: The Collision (The Shield & The Trench)**<br>Creation of the Middle Mountains and the "Northern Anvil."<br>**Crucial:** The Southern Plate subducts under the North, creating the **Talabec Graben**. | **Step 2: Orogeny OE2**<br>1. Define Vector Axes (Middle Mtns, Barren Hills).<br>2. Execute Ridge Generation (High uplift).<br>3. **Subsidence Routine:** Apply a gradient mask south of the ridge line to depress the terrain (The Talabec Trench).<br>4. **Run Erosion:** Erode OE2 (sharply) and OE3 (further smoothing). |
| **200 MA** | **OE1: The Great Walls**<br>Rise of the Grey Mountains (West) and Worlds Edge Mountains (East).<br>This encloses the "Southern Basin" between OE1 and OE2. | **Step 3: Orogeny OE1**<br>1. Define N-S Vector Axes.<br>2. Execute Ridge Generation (Max uplift, sharp peaks).<br>3. **The Trap:** Ensure the output creates a closed topographic bowl in the South (Reikland/Stirland/Averland).<br>4. Run Erosion on all layers. |
| **100 MA** | **The Ice Age & The Meteor**<br>1. Glaciation covers the North.<br>2. **The Black Water Event:** Meteor impact.<br>3. **The Paleo-Lake:** Meltwater fills the Southern Basin. | **Step 4: Accumulation & Impact**<br>1. **Crater Gen:** Apply radial excavation at Black Water coords.<br>2. **Sedimentation:** "Fill" the Southern Basin to a water level (e.g., 300m). Flatten terrain below this level (Lakebed deposition).<br>3. **Glacial Mask:** Define the Ice Sheet extent (North of Talabec). |
| **0.05 MA** | **The Altdorf Breach**<br>The Southern Lake bursts through the OE2 barrier north of the Reik-Stir confluence. | **Step 5: Hydraulic Catastrophe**<br>1. Identify the lowest point in the OE2 barrier (The Breach).<br>2. **Carve:** Run an aggressive "Stream Power" erosion agent starting from the breach point, cutting the Altdorf Gap.<br>3. **Deposit:** Distribute the eroded material into the Wasteland (The Delta). |
| **0.01 MA** | **The Great Melt & Loess Distribution**<br>1. Scouring of the North.<br>2. Deposition in Kislev (Westerlies).<br>3. Deposition in South (Katabatic). | **Step 6: Surface Processes**<br>1. **Scouring:** Apply negative height modifier to the North (stripping topsoil).<br>2. **Kislev Loess:** Apply gradient-based deposition (West->East wind vector) filling valleys in Kislev.<br>3. **Southern Loess:** Apply "Snow-Drift" style deposition against the Northern slopes of the Grey/Black Mountains.<br>4. Final Thermal Erosion to smooth the Loess piles. |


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
**Role:** Catastrophic Drainage
**Epoch:** 0.05 MA

### Concept
Simulates the specific event where the Southern Paleo-Lake burst through the OE2 barrier. This is not generic erosion; it is a high-energy directed event that carves a specific canyon (The Altdorf Gap) and deposits a specific fan (The Wasteland).

### Algorithm
1.  **Target Identification:** Locate the `Breach_Coordinate` (North of Reik-Stir confluence).
2.  **The Saw:**
    * Spawn a "Stream Power" agent at the breach point with **infinite water volume**.
    * Walk the agent downstream (following the gradient) until it hits the Sea Level base.
    * Aggressively lower terrain along this path to a target profile (The Canyon).
3.  **The Dump (Wasteland Delta):**
    * Identify the "Exit Point" where the flow hits the -50m base level (Marienburg).
    * Generate a **Radial Sediment Fan** (Cone shape).
    * Add height to the map in this fan, building the marshlands up from the sea floor.

### Inputs
* `breach_coords`: (x,y).
* `lake_level`: The height of the water behind the dam (defining potential energy).

### Integration
Drastically modifies `elevation_map` locally.



# Wiki: 06_Glacial_Scouring.md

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

### Inputs
* `ice_limit_mask`.
* `scour_depth`.

### Integration
Subtractive modification to `elevation_map`.




# Wiki: 07_Aeolian_Deposition.md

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

### Inputs
* `wind_vector`: Direction of transport.
* `deposition_map`: Where the dust lands.

### Integration
Additive modification to `elevation_map`.




# Wiki: 08_Subsidence_Isostasy.md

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


# Wiki: 09_River_Network_Generation.md (NEW)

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



# Wiki: 10_Emergent_Lakes.md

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