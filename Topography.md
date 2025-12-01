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
1. Use the "Wrap" option to reproject the blocky DEM into 100m resolution