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
## Mountain Generation Algorithm (Vector-to-Voxel)

To avoid "Perlin Mush" and the artificial look of dendritic (fern-like) fractals, mountains are generated using **Domain Warped Vector Spines**:

1.  **Skeletonization:** Define the primary tectonic axis (LineString) based on the Orogenic Event vector.
2.  **Fold Belt Generation:** Instead of recursive branching, generate a swarm of **parallel and oblique sub-ridges** offset from the primary axis.
    * *Mechanism:* Create copies of the axis distorted by low-frequency noise.
    * *Geology:* This simulates *en echelon* folding and thrust belts (e.g., the parallel ridges of the Alps) rather than river-like drainage patterns.
3.  **Vector Domain Warping:** Apply distinct spatial distortion to the **vertices** of these lines *before* rasterization.
    * *Action:* Displace nodes using high-amplitude Simplex noise.
    * *Result:* Straight geometric lines become gnarled, organic, "braided" spines.
4.  **Rasterization:** Burn these warped vectors into the heightmap.
    * Use a non-linear falloff (e.g., **Witch of Agnesi** or Gaussian) to define the ridge cross-section.
    * **Accumulate** height where warped ridges overlap to create massive nodal peaks.
5.  **Multifractal Texturing:** Multiply the smooth ridge shapes by high-frequency `RidgedMultifractal` noise to add the final jagged rock surface texture.
