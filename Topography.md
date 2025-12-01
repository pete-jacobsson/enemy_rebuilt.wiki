# Topography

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
(( "wfrp_empire_topo_nodatad@1" <= 220 AND "wfrp_empire_topo_nodatad@1" > 170 ) * 200) + 
(( "wfrp_empire_topo_nodatad@1" <= 170 AND "wfrp_empire_topo_nodatad@1" > 150 ) * 400) + 
(( "wfrp_empire_topo_nodatad@1" <= 150 AND "wfrp_empire_topo_nodatad@1" > 100 ) * 800) + 
(( "wfrp_empire_topo_nodatad@1" <= 100 AND "wfrp_empire_topo_nodatad@1" > 50 ) * 1600) + 
(( "wfrp_empire_topo_nodatad@1" <= 50 ) * 3200)`


## Base DEM smoothing
1. Use r.neighbors to smooth. Average over 21 pixels, save to memory.
2. Use raster calculator with the following expression to de-erode peaks, and "re-instate" sea. Note that the exponential (here 1.1) controls how "jagged" the end product becomes.

`("wfrp_empire_topo_base_dem@1" = 0 ) * 0  + 
( "wfrp_empire_topo_base_dem@1" = 3200 ) * 3200 + 
( 
  ( "wfrp_empire_topo_base_dem@1" > 0 AND "wfrp_empire_topo_base_dem@1" < 3200 ) * ( 3200 * ( "Neighbors@1" / 3200 ) ^ 1.1 ) 
)`


3. Use the "Wrap" option to reproject the blocky DEM into 100m resolution with a bilinear interpolation.

4. Build the Perlin noise to represent hills. I used the following parameters:
* At base 0 (seed 0), a noise with scale 1000 (major hills).
* At base 1, a noise with scale 500. This is "mountain noise".
* At base 2, a noise with scale 100. This is "mountain noise".
* At base 3, a noise with scale 50. This is "mountain noise".


5. Import and wrap:
* Major rivers
* Rivers
* Lakes + Sea
* "The North"

6. Compose the topology map:
* Carve the rivers (depress all by 20)
* Carve the major river valleys (depress by another 20)
* Apply the base 0 noise throughout the map with a multiplier of 200 (just over 100m of elevation). Do not apply where lakes, sea, or river valleys. Apply at half value to major river valleys.
* Apply the base 1 noise at altitudes of 500+ and the north with a multiplier of 400.
* Apply base 2 noise at altitudes of 1000+ with a multiplier of 800.
* Apply base 3 noise at altitudes of 2000+ with a multiplier of 1600

7. Fill in the depressions and save the map of fill ins as lakes (use r.fill)