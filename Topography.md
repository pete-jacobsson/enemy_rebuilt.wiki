# Topography

**IMPORTANT:** For much of the topography we work with int16 rasters with a scale factor of 2. So 100m is 200 altitude units!

## Stop & think and get the story right
Now it was time to take a step back and think what we wanted to have achieved in the worldbuilding department for the purposes of the campaign:
* We need to keep the big moubntains on the edges
* We want the north of the Empire to be defined by rough terrain and poor, heavy, non-draining soils
* We want the south to be a breadbasket area
* We want Kislev to be agriculturally strong
* We want the north to be mineral rich and the south to be mineral poor. This includes limited mineral availability in the foothills of the Grey and World's edge mountains.

How do we actually achieve this?
* The big mountain chains would be the result of recent orogeny (Orogenic event 1, or OE 1).
* The north parts of the empire would be the remnants of an older, heavily folded orogenic process that will have occupied everything from the barren hills to the Sea of Claws and the Kislev border (OE2).
* The Kislevite plain, the plains of the Wastelands and the "southern breadbasket are alluvium developed between the OE1 of the grey mountains and the World's edge mountains, and the OE2 terrain of the northern provinces.
* The blobs of higher terrain in the south are due to remnants of an even more ancient orogenic process and explain why the terrain is more elevated than in the Wasteland (OE3).
* Thus the south is rich, well-drained alluvium, as is most of Kislev.
* North and Kislev would have also been subject to glaciation at some point.
* Within the "North" we have several canonical chains, such as the Middle mountains and the lower Barren hills etc. We assume that the Middle mountains were the peak area of OE2, with the whole becoming slightly more elevated (average of ca. 50m above the level of the southern plain - not enough to show on major maps, but enough to form that bread basket alluvium). The presence of those hills would have also created older alluvial plains, subject to glaciation.
* The channel of the Taalrunbning through an otherwise "rugged" north can be explained by two main factors: OE2 hills enforcing division of waters and the Talabec foreland basin. The latter emerged as the northern plate elevated the Middle Mountains, while a southern plate folded into the Barren Hills and then subducted into the Talabec basin. The division of waters between the Taal and the Urskoy requires an OE2 chain to be inserted between them. Otherwise, the more logical drainage for the sources of the Taal would have been the Urskoy basin (why run across the post OE2 terrain of the north if you can drain straight to the sea over less impacted glacial terriotry?). Likewise we need OE 2 hills reaching into the World's edge mountains between the Taal and the Stir. Note that this splits of Ostermark from Stirland with a natural border. *
* The Southern Foreland (OE3 Remnants) [Gemini-generated from prompt]: The Southern Provinces sit upon an ancient, eroded block of crystalline rock (OE3) that was levered upwards as a "forebulge" during the violent rise of the Grey and World's Edge Mountains (OE1). Lying just south of the glacial limit, this uplifted tableland escaped the scouring ice that stripped the North. Instead, it served as a windbreak, trapping deep layers of windblown Loess to form a rich agricultural crust. Today, the landscape is defined by these fertile, golden plateaus dissected by the deep, winding gorges of ancient rivers that have sliced through the soft soil down to the bedrock roots.

There are the two more subtle issues: 1. how come Kislev has good soils, while the north of the Empire is stuck with poor acidic soils; 2. How come the north has all the minerals. For this my middle school understanding of geology ran out, so the suggestions are from Gemini.
1. The soil paradox is solved by a composition of three factors. North of the Empire is sitting on hard rock geology that is nutrient poor. Kislev is sitting on an ancient sea bed. The North was scourged by the restreating ice. Then the westerlies blew the dust onto Kislev, where this formed a nice layer of loess. Last, OE2 terrain was a plug with no obvious drainage leading to the emergence of sour moors and peat bogs. Meanwhile Urskoy drained nicely, and elsewhere the water percolated into aquifiers through porous substrate. We also had katabatic winds blowing dust from the north onto the southern provinces. *Csampaign note: one of the nine eyes will have written about it - leading to anger among the Ulricans*
2. Minerals - The OE1 mountain minerals are still deep beneath the surface in the foothills. Not too deep for dwarves, but deep enoughg for the Imperials. OE2 mountains are more eroded, with the mineral veins more exposed.

*Gemini-generated*: Your Model: Plates from OE2 disappear, new plates appear for OE1. Geological Verdict: VIABLE (With distinct terminology).

Plates don't "vanish," they Fuse (suture) and then Reorganize.

    OE2 (The North-South Collision):

        Plate A (North) hits Plate B (South).

        They smash, create the Middle Mountains, and fuse together. They are now one solid block of crust (The Empire Craton). The motor for that collision dies.

    The Pause: millions of years of erosion (The Scouring).

    OE1 (The East-West Squeeze):

        New tectonic forces emerge. A plate from the West (Bretonnia) and a plate from the East (Dark Lands) start compressing the fused Empire block.

        The "Wedge" from the North isn't a new plate; it's the Old OE2 Block acting as a rigid anvil.

        The softer rocks around it (Grey Mtns, Worlds Edge) buckle and fold around this hard, ancient wedge.


Most of these things would have happened way before the Slann showed up, not to mention any first vestiges of Chaos. The end of the Ice Age would be around 9000 BP due to the Slann mucking around with the orbit and suchlike. All the orogeny would have had to happen hundreds of thousands to hundreds of millions of years before this point: the south of the Empire was already a relatively high-lying (200m) fertile plateau long before the Slann.


## Implementation plan *Gemini Generated*

**Version:** 2.0 (Refined)
**Philosophy:** Hybrid Synthesis.
We do not rely solely on noise to generate the world. Instead, we use a "Geological Control Map" (GCM) to enforce the physical history of the Empire (Orogenic Events 1-3, Glaciation, and Hydrology), using procedural algorithms only to texturize and erode these established truths.

---

### Phase 1: Ingestion (The Sources of Truth)
We load the master control datasets that define the "Director's Cut" of the geography.

* **Input 1: The Geological Control Map (GCM):** A manually authored 5-Zone Mask defining the tectonic domains.
    * *Zone 1:* OE1 Mountains (Alpine / The Crumple Zone).
    * *Zone 2:* OE2 Shield (Granitic / The Anvil / The Barrier).
    * *Zone 3:* OE3 Foreland (Uplifted Plateau / The Breadbasket).
    * *Zone 4:* Suture/Subsidence Zones (Talabec Graben).
    * *Zone 5:* Sedimentary Basins (Kislev / Wasteland / Paleo-lakes).
* **Input 2: The Canonical DEM:** The coarse, low-resolution heightmap (0, 300, 600, 1200, 2400m steps).
* **Input 3:** River Vectors.
* **Input 4:** Lakes polygon.
* **Input 5:** Sea Polygon.

---

### Phase 2: Macro-Sculpting (The Foundation)
**Goal:** Address the "Blocky DEM" artifacts and enforce the distinct base elevations for OE3 vs. Lowlands (Refinements 1 & 2).

* **Step A: De-Stepping:** The Canonical DEM is quantified into 5 levels. We apply a wide-radius Gaussian Blur to the base elevation to turn these "steps" into continuous slopes, creating a smooth canvas for detailing.
* **Step B: The Uplifts:**
* *Logic:* The canonical DEM currently sets the base elevation for both Marienburg (Zone 5) and Wissenland (Zone 3) to 0m. To enforce the physical reality of the "Southern Forebulge," we must mechanically separate them.
* *Action:* We target **Zone 3** pixels that are currently at 0m base elevation. We apply a procedural **Uplift of +200m**.
    * *Effect:* This raises the Reikland/Stirland tableland above the northern sedimentation basins.
    * *Hydrology:* This creates the necessary gravitational potential energy. The Reik is no longer flowing across a flat plane; it is now flowing *off* a plateau, forcing it to incise the "Reik Canyon" and "Altdorf Gap" as it exits the raised Zone 3 and drops into the Zone 5/4 lowlands.
* *Action:* We target also target Zone 4 with 100m elevation rise and zone 2 with 200m elevation increase.
* **Step C: The Subsidence Ramp:**
    * *Logic:* In **Zone 4**, we forcibly blend the terrain downwards into a trench shape where the Southern Plate dives under the Northern Anvil, ensuring the Talabec has a valid tectonic container.

---

### Phase 3: The Coordinate Warp (River Gravity)
**Goal:** Align the mathematical fabric of the world with the hydrological reality.

* **Action:** We generate a "Warp Field" based on the River Vectors.
* **Effect:** The coordinate system $(x, y)$ is pinched and pulled towards major rivers. This ensures that when we apply tectonic noise in the next phase, the mountain ridges and valleys will naturally curve to follow the river flow, avoiding the "rivers crossing ridges" paradox.

---

### Phase 4: Tectonic Texture Splatting
**Goal:** Apply specific noise frequencies to simulate the material properties of each zone (Refinement 2).

* **Zone 1 (OE1 - Alpine):**
    * *Algorithm:* `Distance2Sub` (Cellular).
    * *Texture:* High Amplitude, Sharp Ridges, High Frequency. Simulates young, jagged, folded rock.
* **Zone 2 (OE2 - Shield):**
    * *Algorithm:* `Distance` (Inverted Cellular) + Heavy Perturbation.
    * *Texture:* Medium Amplitude, Rounded Humps, "Melted" appearance. Simulates ancient, ice-scoured granitic drift and moors.
* **Zone 3 (OE3 - Plateau):**
    * *Algorithm:* `Perlin/Simplex` (FBM).
    * *Texture:* Low Amplitude, Low Frequency. Simulates a rolling, soil-covered tableland.
* **Zones 4 & 5 (Basins):**
    * *Action:* **Null.** No tectonic noise is applied here. These areas are reserved for sedimentary simulation in Phase 6.

---

### Phase 5: Hydrology & The Breaches
**Goal:** Enforce the dominance of water over rock, including the specific "Reik Breach" history (Refinement 4).

* **The Reik Breach:**
    * *Narrative:* The Reik basin (south of Altdorf) was once a paleo-lake trapped behind the OE2 ridge. It eventually breached this barrier.
    * *Action:* We verify the "Breach Point" in the GCM where the Reik crosses the Zone 2/3 boundary. We apply an aggressive **Erosion Mask** here to carve the "Altdorf Gap," simulating the catastrophic drainage of the ancient lake.
* **Global Exclusion:**
    * *Action:* Apply a `RiverMask` (Multiplier = 0.0) to all Tectonic layers along the river vectors. This ensures the rivers always flow on the "Base" (Phase 2) geometry, never blocked by Phase 4 noise.

---

### Phase 6: Sedimentary Basins & Blending
**Goal:** Simulate deposition in Lowlands and blend the harsh geological edges (Refinements 1 & 6).

* **Basin Simulation (Zones 4 & 5):**
    * *Mechanism 1 (Scroll Bars):* Apply heavily warped, low-amplitude noise to create levee/scroll-bar textures parallel to flow.
    * *Mechanism 2 (Drainage Bias):* Apply a subtle V-gradient towards the river center to ensure local tributaries drain correctly.
    * *Mechanism 3 (Terracing):* In Kislev (Zone 5), apply subtle quantization to simulate ancient shorelines/steps.
* **The Paleo-Lake Effect (Southern Zone 5/3 pockets):**
    * In the Nuln/Reik basin, apply deep sedimentary smoothing to represent the silt floor of the drained lake.
* **Edge Blending (Refinement 1 & 3):**
    * *Logic:* The uplifted OE3 Plateau cannot just "drop" into the marshlands; it must erode.
    * *Action:* We identify the border pixels between Zone 3 (Plateau) and Zone 5 (Basin). We apply a **Thermal Erosion** pass or a **Gaussian Blur Ramp** specifically to these edges. This creates "foothills" and dissected bluffs rather than cliffs, ensuring continuity.

---

### Explicit Edge Handling Strategy (Revised)
How we ensure realistic, multi-fractal transitions between disparate geological zones:

1.  **Fractal Suture Roughening (The "Coastline" Effect):**
    * *Critique:* Simple blurring creates unnatural, uniform "ramps" between geological zones. Real geological boundaries (unconformities/faults) are jagged and complex.
    * *Action:* Before using the GCM for any height calculations, we apply **Domain Warping** to the mask boundaries.
    * *Algorithm:* We generate a high-frequency "Warp Noise" field. We use this to displace the coordinates used to read the GCM.
    * *Result:* The smooth curves drawn in QGIS become jagged, multi-fractal edges. The different geological zones will "interlock" and dither into each other, mimicking the complexity of a real coastline or fault scarp.

2.  **Differential Blending:**
    * After the fractal roughening, we split the map into boolean weights (0.0 to 1.0) and apply a strictly controlled blur:
    * *Hard Boundaries (Zone 1 vs 2):* Minimal blur. Preserves the sharp, fractal "Fault Line" created in step 1.
    * *Soft Boundaries (Zone 3 vs 5):* Moderate blur *applied on top* of the fractal edge. This turns the jagged edge into a series of dissected bluffs and spurs (the "foothills" effect) rather than a simple smooth ramp.




Assume we are working from the standard base topo jpg (attached to this repo).


## Base DEM definition
1. Determine the altitude bounds
> * x > 220 = 0
> * 170 < x =< 220 = 200
> * 150 < x =< 170 = 400
> * 100 < x =< 150 = 800
> * 50 < x =<  = 1600
> * x =< 50 = 3200

This gives us the following expression for the QGIS raster calculator:

`(( "wfrp_empire_topo_nodatad@1" > 220 ) * 0) + 
(( "wfrp_empire_topo_nodatad@1" <= 220 AND "wfrp_empire_topo_nodatad@1" > 170 ) * 0) + 
(( "wfrp_empire_topo_nodatad@1" <= 170 AND "wfrp_empire_topo_nodatad@1" > 150 ) * 300) + 
(( "wfrp_empire_topo_nodatad@1" <= 150 AND "wfrp_empire_topo_nodatad@1" > 100 ) * 600) + 
(( "wfrp_empire_topo_nodatad@1" <= 100 AND "wfrp_empire_topo_nodatad@1" > 50 ) * 1200) + 
(( "wfrp_empire_topo_nodatad@1" <= 50 ) * 2400)`

## Phase 2 actions:
* Destepping: smoothing window size = 64. 



## Phase 4 Action plan:
The "Bedrock & Skin" Implementation Plan

We differentiate the zones simultaneously during Phase 4. For every pixel, we determine the Zone ID, and that ID dictates both the Bedrock algorithm and the Skin algorithm used. We do not generate a "generic" world and then modify it; we generate distinct geological materials side-by-side.
Zone 1: The Alpine Peaks (OE1)

    The Bedrock (Structure): Distance2Sub (Cellular).

        Role: Creates the violent "Dragon’s Back" ridge lines and V-shaped valleys of young, folded mountains.

        Shape: Sharp, linear, interconnected spines.

    The Skin (Texture): Ridged Multifractal.

        Role: Simulates shattered rock and exposed strata.

        Modulation: Altitude-Biased.

            Peaks (>1500m): High Amplitude. The noise is added essentially "raw" to create jagged crags.

            Valleys (<1500m): The noise is heavily dampened or inverted. instead of adding spikes, we add "bulge" to simulate scree slopes piling up at the bottom of cliffs.

Zone 2: The Ancient Shield (OE2)

    The Bedrock (Structure): Distance (Inverted Cellular) + Heavy Domain Warp.

        Role: Creates the "Monadnock" look—isolated, rounded domes of hard granite that have resisted erosion.

        Shape: Disconnected, knobbly lumps rather than linear ridges.

    The Skin (Texture): Billow or Turbulence.

        Role: Simulates the "scoured" look of glaciated terrain.

        Modulation: Slope-Biased.

            Steep Faces: Rough texture (exposed granite faces).

            Tops & Bottoms: Smoothed texture. The tops have been sanded round by ice; the bottoms are filled with peat bogs and glacial till (the "detritus" you requested).

Zone 3: The Loess Plateau (OE3)

    The Bedrock (Structure): Simplex (Low Frequency).

        Role: Defines the underlying sandstone tableland.

        Shape: Broad, gentle undulations. Long wavelengths (5-10km).

    The Skin (Texture): FBM (Fractional Brownian Motion) - Ultra Low Amplitude.

        Role: Simulates deep soil (Loess).

        Modulation: Uniform.

            Unlike the mountains, we want uniformity. The "Skin" here should effectively be a "blur" filter of noise, smoothing out any sharp edges in the Bedrock to imply that 20 meters of windblown dust covers the hard rock.

Zone 4: The Talabec Graben (The Suture)

This zone requires a unique composite approach because it represents a transition of materials.

    South Face (Subsiding OE2):

        The Bedrock: Same Inverted Cellular as Zone 2, but Clamped. We calculate the granite domes, but we mathematically "sink" them so only the top 20% pokes above the sediment level.

        The Skin: "Mud Masking". We calculate the Zone 2 granite texture, but we linearly fade it out as elevation drops. The valleys become perfectly flat (sediment), while the island tops remain rough (rock).

    North Face (Sediment Trap):

        The Bedrock: Directional Perlin.

        Shape: Very subtle linear dunes or levees running parallel to the river flow (using the Warp Field).

        The Skin: Micro-Noise. Tiny, grainy noise (sand/silt texture) just to break up the perfect flatness of the digital polygon.

### Phase 4 workflow
Workflow A: The "Just-In-Time" Integrated Engine (Recommended)

Concept: This approach upgrades your existing CoordinateEngine (in terrain_engine.py) to ingest the Phase 3 artifacts (Warp/Masks) as "read-only" layers. Instead of calculating warping on the fly, it reads the warp_x/y TIFFs in chunks. It then generates the fractal noise mathematically for that specific chunk using PyFastNoiseSIMD on the warped coordinates, blending different noise types into the accumulation buffer before writing to disk.

The Pipeline:

    Chunk Iterator: The engine processes the map in horizontal strips (e.g., 1024 rows).

    Input Loading: For the current strip, load:

        phase3_b_carved.tif (Base Elevation).

        phase3_warp_x.tif & phase3_warp_y.tif.

        mask_geology.tif.

        phase3_warp_influence.tif.

    Coordinate Disturbance: Create local x_coords and y_coords arrays for the strip and add the loaded warp offsets.

    Multi-Noise Generation:

        Initialize PyFastNoiseSIMD.

        Pass 1 (Alpine): Config generator for Zone 1 (High amp/Ridged). Generate noise on warped coords. Add to buffer where mask_geology == 1.

        Pass 2 (Shield): Config for Zone 2. Generate. Add where mask_geology == 2.

        (Repeat for required zones).

    Suppression & Merge: Multiply the accumulated noise buffer by (1.0 - Influence) and add it to the Base Elevation.

    Write: Save the strip to the output file.

    Pros:

        Highest Fidelity: Noise is calculated on the exact distorted coordinate, ensuring perfect "flow" without pixel resampling artifacts.

        Memory Efficient: Only one strip exists in RAM at a time.

        Extensible: Easy to add new geological zones by just adding a "Pass" in the loop.

    Cons:

        CPU Heavy: Calculating 3-4 layers of SIMD noise for every pixel is computationally expensive.

        Complexity: Requires careful alignment of arrays (Geology masks, Warp arrays, and SIMD padding) inside the chunk loop.
