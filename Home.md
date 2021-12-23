Welcome to the cs-osm-import wiki!

# Bounding Box
The most important piece of information to have when using this mod is the bounding box of the area you'd like to replicate in the game.

The bounding box consists of two coordinate pairs and represents the lower left point and the upper right point of an imaginary box that surrounds the area of interest on a map.

You will get this bounding box (highlighted below) in the Readme file contained in the files you download from Terrain.party, the usage of Terrain.party is not covered here as their own [documentation](https://www.reddit.com/r/CitiesSkylines/comments/2y6yr4/) has already covered it quite well.

Note: Terrain.party no longer returns height map data. See ArcGIS section for getting your height map.

![Bounding Box Coordinates](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.57.09+PM.png)


# Using the Mod
*The game engine limits the number of road segments to 32767. If the mapping data you're attempting to import exceeds this limit, no additional road segments will be placed from the data.*

# Height Map

## Getting DEM Data

### ArcGIS API

The new source of USGS/NOAA Data is provided through an ArcGIS API. There are many formats and options available
but the on that work with Cities:Skylines out of the box is the `Signed 8-bit PNG` format. The previous dataset
only offered `Unsigned 8-bit PNG` which did not have any terrain data below sea level (`elevation < 0`) since all height
has to be express as a positive integer. With this new dataset and a `Signed 8-bit PNG` format, it's now possible to
get terrain below sea level as a negative integer. You will now have realistic underwater features, including bays, tidal rivers, 
channels, etc. This is only available in certain coastal areas of the US at the present time, but it represents the most complete
dataset.

[Digital Elevation Model (US Only)](https://gis.ngdc.noaa.gov/arcgis/rest/services/DEM_mosaics/DEM_tiles_mosaic/ImageServer/exportImage)

If you are outside the US, or your region in the US is not mapped in the above dataset, you can use the global dataset:
[Global Digita Elevation Model](https://gis.ngdc.noaa.gov/arcgis/rest/services/DEM_mosaics/DEM_global_mosaic/ImageServer/exportImage)

The coordinates that you get from Terrain.party do not map directly onto the mosaic tiles in this dataset. When you enter your bounding box and 
make the request, you can preview the result by changing the format to `HTML`. If it adjusts the bounding box to better correspond to the mosaic 
tiles, use this new value when making your roads, it will make the road making process cleaner as the GIS data will line up better.

### Export
You'll need to fill in your bounding box below and set all of the options with a red arrow to the pictured values. You can change the format
to `HTML` in order to preview the image first.

![](https://osm-import.s3.amazonaws.com/v2/dem-creation/DEM+Step+2-5.png)

### Download Image

Once you click on the `Export Image (GET)` button, you will download the image data in your browser. Right click on the image and hit Save As,
and place it in your height map folder.

![](https://osm-import.s3.amazonaws.com/v2/dem-creation/DEM+Step+6.png)
![](https://osm-import.s3.amazonaws.com/v2/dem-creation/DEM+Step+6-2.png)

### Image Manipulation

You may want to further refine your height map in order to boost or flatten the elevation changes. You can do this by slightly changing the
brightness of the image as well as the contrast in order to magnify the difference between elevation intervals. This can improve the definition
and make for a sharper transition from land to water in shallow coastal areas. Save this new height map in your height map folder along with the
original so that you can compare them in game to see what gives you the best result. It doesn't take much adjustment to really alter the terrain, so make small adjustments until you're familiar with its impact. You may also apply other image filters in something like Gimp or Photoshop, like a blur filter to better blend the data to reduce the amount of smoothing you need to do manually in the map editor.



![](https://osm-import.s3.amazonaws.com/v2/dem-creation/DEM+Step+7-4.png)

# Making Roads In Game
To start using the mod, with your bounding box coordinates in hand, start Cities Skylines and click on the Editors menu option

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(1).jpg)

Select the New option underneath the Map Editor

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(2).jpg)

Choose a map style

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(3).jpg)

Import your height map first, as all road placement is dependent on the surface elevation beneath it. That includes water as well.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(4).jpg)
![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(5).jpg)

Once you have your height map imported you'll notice the terrain detail is fairly fine, but there is jaggedness between each elevation level. This
is due to the underlying data resolution and in some areas this may not be a big deal, but generally to make the map more friendly to Cities:Skylines
engine, you'll want to smooth the terrain slightly.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(6).jpg)

Open the terrain tools and choose soften

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(7).jpg)

I generally go with the largest brush size with a strength of about `.20`, this is a good balance between retaining detail, but smoothing enough
that road placement and overall appearance does not look out of place compared to the stock maps. I try to not brush the coastline too much as 
that can cause finer detail to be lost or end up under water. Things like wharves, jettys, and docks will just turn into sandy blobs.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(8).jpg)

Once you're happy with your height map and terrain detail, it's time to set your sea level. This is a **critical** step for coastal areas, as road placement depends directly
on the height of the surface beneath it including water. 

Without water your bridges will look like this:

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(10).jpg)

You'll want to set your sea level height as closely to the limit as possible without inundating low lying areas that are not flooded in the real world.
This will give you sandy terrain where you're likely to have mudflats or sand beaches in reality. You can set the sea level more accurately by typing in
a value in the textbox above the slider. If you are in an area that is not coastal and you have rivers, you should place water sources  to fill in the river
basin if it is not filled by raising the sea level.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(13).jpg)

You should now have a map that's ready for road placement.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(17).jpg)

Locate the road icon to the right-hand side in your toolbar, this will launch the OSM Import window. I would recommend leaving the default for types
of roads to place. Pedestrian paths can make things pretty messy, but the functionality has been left in if you want to use it. Otherwise the default
settings should yield a pretty accurate result, but you can tweak scale and tolerance if you need it. The tiles to boundary setting is set to 2.5 for
standard 5x5 games, this mod has not been tested with other mods that extend that to 9x9.

Paste in your bounding box coordinates in the `Bounding Box` text field and click `Load From OpenStreetMap`. Once you see the `OSM Data Loaded Successfully`
message, you can click on the `Make Roads` button.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(18).jpg)

It will take some time depending on the speed of your machine. It's quite hard on the sim/game loop to place this many network segments all in one go.
On a Ryzen 9 5900X and a Radeon 6800XT, FPS drops a little and CPU usage spikes, but to place about 14,000 segments take about 3 minutes.

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(19).jpg)

Once all the road segments have been placed and the game engine has caught up and is displaying them, you can now see all of your roads rendered, and
you can start cleaning things up. 

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(20).jpg)

Enjoy!

![](https://osm-import.s3.amazonaws.com/v2/osm_in_game+(22).jpg)

# Addendum

This mod does **not** aim for 100% real world accuracy. When it comes to things like intersections where you have many segments joining in the same 
area, you will need to clean up roads. Some real world roads are just kind of messed up to begin with, and when placed in game, continue to be
messed up. Your best course of action is to just use the map editor to bulldoze those sections and recreate them once you're in game.

You will need to make or complete highway and rail connections to the outside world and otherwise prepare your map to be fully usable in game.

The goal of this mod is to provide a **starting point** for modeling a real world city with reasonably accurate roads mapped onto real
terrain. It's not perfect and probably never will be.

If you find the scale of the height map or road placement to be too small, you can play around with the scale factor in the settings before placing
roads, this is a percentage based scaling factor and I make no guarantees that it will provide a usable result. You would also need to scale the
underlying height map in proportion to the road scaling factor, but these two values may not directly relate to one another, you'll need to experiment.