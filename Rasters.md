*WHAT ARE RASTERS?*

In short, rasters are cells that have values and are arranged into rows and columns.  Examples of rasters include scanned maps, imagery data, and surface maps (the example that is used in this repository).

![intro to rasters](https://cloud.githubusercontent.com/assets/20543318/18321112/a852883e-74fa-11e6-9177-358f5e1ec00d.jpg)

*IMPORT A RASTER*

Use either the raster library or the sp package to import raster data.

1. RASTER LIBRARY

 - Using the raster package will return a RasterLayout object and you will need to visualize using the plot() function.
 - To import name a object and use raster() function.  For example:   *object* <- raster("folder location.tif")
 - To view the map with a legend, use plot().  For example:  plot(*object name*)

2. SP PACKAGE
   
 - Using the SP package will return a SpatialGridDataFrame and you will need to visualize using the spplot() function.
 - To import name a object and use readGDAL() function.   For example:   *object* <- readGDAL("folder location.tif")
 - To view the map with a legend, use spplot().  For example:  spplot(*object*)

Code is on ["Rasters.R"][16] script.

*RASTERS IN LEAFLET*

Use the raster() function to import the raster layer.  You will need to specify color scheme using the colorNumeric() function.  Name an object 'pal', and call the colorNumeric() funtion.  Then specify color scheme choices using "c()", set the color values to the raster object and write code that specifies any part of the raster that has no value to transparent.  For example:

pal <- colorNumeric(c("#0C2C84", "#41B6C4", "#FFFFCC"), values(*object*), na.color = "transparent")

Now that there's a object named 'pal' for the color scheme we can add this to leaflet.  First add leaflet() and tiles() separated by the maggrittr (%>%) operator.  Then add the raster using the addRasterImage() fucntion.  Within the addRasterImage() function, you'll need to specify the data, colors, and opacity.  Then you can add legend if you'd like using the addLegend() function.  For example:

leaflet() %>% addTiles() %>%  addRasterImage(climate, colors = pal, opacity = 0.8) %>%  
    addLegend(pal = pal, values = values(climate), title = "Annual Rain")

*You will get a result that looks like this.  Code is available in the ["Leaflet.R"][14] script under "RASTER LEAFLET" section. 
![raster_leaflet](https://cloud.githubusercontent.com/assets/20543318/17521927/2b5cd548-5e23-11e6-9561-62258babb455.jpeg)





[1]: http://www.srh.noaa.gov/srh/ssd/mapping/
[2]: http://www.srh.noaa.gov/srh/ssd/mapping/
[3]: https://gdg.sc.egov.usda.gov/GDGHome.aspx
[4]: http://www.ncdc.noaa.gov/ibtracs/index.php?name=ibtracs-data
[5]: http://leaflet-extras.github.io/leaflet-providers/preview/index.html
[6]: http://www.epsg-registry.org
[7]: https://www.census.gov/geo/maps-data/data/tiger-line.html
[9]: https://www.census.gov/geo/maps-data/data/tiger-data.html
[11]: https://github.com/dukevis/learnr/blob/master/Mapping/AttributeJoin
[12]: https://github.com/dukevis/learnr/blob/master/Mapping/Basemaps
[13]: https://github.com/dukevis/learnr/blob/master/Mapping/Clip
[14]: https://github.com/dukevis/learnr/blob/master/Mapping/Leaflet
[16]: https://github.com/dukevis/learnr/blob/master/Mapping/Rasters
[17]: https://github.com/dukevis/learnr/blob/master/Mapping/Shapefile2GeoJSON
[18]: https://github.com/dukevis/learnr/blob/master/Mapping/Shapefiles
[19]: https://github.com/dukevis/learnr/blob/master/Mapping/Spatial_Join
[20]: https://github.com/dukevis/learnr/blob/master/Mapping/csv
[21]: https://github.com/dukevis/learnr/blob/master/Mapping/csv2leaflet
[22]: https://duke.box.com/v/LearnR
[23]: https://github.com/dukevis/learnr/blob/master/Mapping/Merge.R
[24]: https://github.com/dukevis/learnr/blob/master/Mapping/GeoJSON