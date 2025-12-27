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

To avoid "Perlin Mush," mountains are generated using a semi-vector approach:

1.  **Skeletonization:** Define the primary axis (LineString).
2.  **Fractal Branching:** Iteratively grow child branches from the parent axis at acute angles (30-60 degrees).
    * *Iteration 1:* Primary Ridge (High Amplitude).
    * *Iteration 2:* Spurs (Medium Amplitude).
    * *Iteration 3:* Foothills (Low Amplitude).
3.  **Rasterization:** Burn these lines into a temporary heightmap using a `Distance -> Height` falloff curve.
4.  **Domain Warping:** Apply a coordinate distortion (River Warp + Noise Warp) to the rasterized lines to break straight edges.
5.  **Multifractal Noise:** Multiply the ridge shape by high-frequency Ridged Noise to add rock texture.
