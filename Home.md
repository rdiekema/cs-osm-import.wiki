Welcome to the cs-osm-import wiki!

# Bounding Box
The most important piece of information to have when using this mod is the bounding box of the area you'd like to replicate in the game.

The bounding box consists of two coordinate pairs and represents the lower left point and the upper right point of an imaginary box that surrounds the area of interest on a map.

You will get this bounding box (highlighted below) in the Readme file contained in the height map files you download from Terrain.party, the usage of Terrain.party is not covered here as their own [documentation](https://www.reddit.com/r/CitiesSkylines/comments/2y6yr4/) has already covered it quite well.

![Bounding Box Coordinates](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.57.09+PM.png)


# Using the Mod
*The game engine limits the number of road segments to 32767. If the mapping data you're attempting to import exceeds this limit, no additional road segments will be placed from the data.*

To start using the mod, with your bounding box coordinates in hand, start Cities Skylines and click on the Tools menu option
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+11.59.35+AM.png)

Select the New option underneath the Map Editor
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+11.59.39+AM.png)

Choose a map style
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+11.59.49+AM.png)

You should see a new icon (highlighted in green) in the map editor toolbar, it looks exactly like the road tool icon but sits next to the map settings icon.
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.00.40+PM.png)

Clicking the icon will bring up the OSM Import mod window, you will want to paste you bounding box coordinates into the field labeled **"Bounding Box"**. Now you're ready to use the mod.
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.01.32+PM.png)

If you haven't already loaded your height map, you can do this now using the built in height map import tool, or the mod can do it automatically for you based on the bounding box. Just click the button labeled **"Load From terrain.party"**.
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.02.01+PM.png)

Once the height map has loaded, you should see the entire map update with the height data. Next you must click the button labeled **"Load From overpass-api.de/"**. This will start the download of the map data from OSM. This can take a little while depending on the number of roads and features of the map. Once the data has downloaded, click the button labeled **"Make Roads"** and the mod will then start to place the road segments onto the map. 
![](https://s3.amazonaws.com/osm-import/Screen+Shot+2016-10-01+at+12.02.08+PM.png)
This can take a while as there are a number of calculations that go into placing each segment.

Once all of the segments have been placed, you can save the map and start using it in game immediately, or you can refine the terrain and placement of road segments to suit your needs.

The placement of roads and intersections is not perfect and you will most likely need to modify the imported objects.
