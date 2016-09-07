[1]: http://www.srh.noaa.gov/srh/ssd/mapping/
[2]: http://www.srh.noaa.gov/srh/ssd/mapping/
[3]: https://gdg.sc.egov.usda.gov/GDGHome.aspx
[4]: http://www.ncdc.noaa.gov/ibtracs/index.php?name=ibtracs-data
[5]: http://leaflet-extras.github.io/leaflet-providers/preview/index.html
[6]: http://www.epsg-registry.org
[7]: https://www.census.gov/geo/maps-data/data/tiger-line.html
[9]: https://www.census.gov/geo/maps-data/data/tiger-data.html
[11]: https://github.com/jlhapp/Basic_Mapping/blob/master/AttributeJoin
[12]: https://github.com/jlhapp/Basic_Mapping/blob/master/Basemaps.R
[13]: https://github.com/jlhapp/Basic_Mapping/blob/master/Clip
[14]: https://github.com/jlhapp/Basic_Mapping/blob/master/Leaflet.R
[15]: https://github.com/jlhapp/Basic_Mapping/blob/master/Merge
[16]: https://github.com/jlhapp/Basic_Mapping/blob/master/Rasters.R
[17]: https://github.com/jlhapp/Basic_Mapping/blob/master/Shapefile2GeoJSON.R
[18]: https://github.com/jlhapp/Basic_Mapping/blob/master/Shapefiles.R
[19]: https://github.com/jlhapp/Basic_Mapping/blob/master/Spatial_Join
[20]: https://github.com/jlhapp/Basic_Mapping/blob/master/csv.R
[21]: https://github.com/jlhapp/Basic_Mapping/blob/master/csv2leaflet.R
[22]: https://duke.box.com/v/LearnR

  
*WHAT ARE SHAPEFILES?*

Shapefiles are spatial files with attribute information and they can be points, lines, or polygons.  For instance, if you have a United States polygon shapefile, each state will have information (i.e. name, abbreviation, FIPS code, etc.) within the attribute table.

![shapefile types](https://cloud.githubusercontent.com/assets/20543318/18320380/90b35f9e-74f7-11e6-9a41-774b483c555f.jpg)

*IMPORT SHAPEFILE*

Use rgdal package and the readOGR function to import a shapefile into R.  The readOGR function will read the projection file.
*new object name*<- readOGR(dsn = "folder location with .shp extension", layer ="name only")

Users can also utilize the maptools package and the readShapePoly function.  The readShapePoly function will NOT read the projection file and you will need to set the projection.
*new object name* <- readShapePoly("folder location with .shp extension")

*VIEW MAP*

Use plot() function to view the map.  The plot() function will display the shapefile with no background.  If a background map is needed, use ggmap or leaflet.  **Code for readOGR and plot are found in the ["Shapefiles.R"][18] script.

If you want to put shapefiles over imagery quickly, use ggmap and RgoogleMaps packages.  First geocode the center of the map using geocode() function.  Then use get_map() function.  **Code is found in the ["csv.R"][20] script.

*CLIP TWO SHAPEFILE LAYERS*

First import both shapefile layers and view the extents of both layers using bbox() function.  If needed, use the spTransform() function to project one layer to the other layer.  Create a new object and set the newly projected layer to the polygon.  In order to export the new spatial data frame to a shapefile, use the writeOGR() function.  **Code is in the ["Clip.R"][13] script and you will get a result like this:

![clip](https://cloud.githubusercontent.com/assets/20543318/17530536/f3403420-5e45-11e6-8718-1ff37892d617.jpg)

*MERGE TWO SHAPEFILE LAYERS TOGETHER*

You will need the rgdal, raster, rgeos libraries.  First import both shapefiles using the readOGR() function.  Finally, use the union function (for example: union(*shp1*, *shp2*)) and plot the result.  **Code is available in the ["Merge.R"][23] script.

*JOIN SHAPEFILE AND CSV ATTRIBUTES*

You will need the sp library.  First import the shapefile and csv files using readOGR() function and read.csv() function respectively.  Note the names of the fields/columns that you will need to merge the two datasets together.  Name a new object and use the merge() function.  The csv fields will essentially be appended to the end of the shapefile fields/columns.  **Code is available in the ["AttributeJoin.R"][11] script.   

*SPATIAL JOIN ON POINT AND POLYGON LAYERS*

Import the rgdal library and both shapefiles.  Use the over() function to return the rows for the column you specify.  Then join back the new data created from the over() function by creating a new variable with a new column that you create.  **See ["Spatial_Join.R"][19] script to view an example.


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
