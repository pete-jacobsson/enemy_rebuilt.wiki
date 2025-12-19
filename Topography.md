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


## Base DEM resolution and smoothing
I used Python with gdgtm to increase the resolution.

Next, I smoothed the DEM by eroding it. This took some trial and error before settling on a relatively minor change. Admittedly using the earlier strategy (i.e. raster calculator in QGIS) might have been more pragmatic, but this got us working with CuPy set up and proved quite fast for a quite advanced process.

Last, I used the Coastal taper to get some sloping towards the sea, but with a narrow coastal plain. Note that this puts the bulk of the Empire above the levels of the European plains!


### Tectonic Foundation
The next step from here was to get the hills to be more hilly etc.