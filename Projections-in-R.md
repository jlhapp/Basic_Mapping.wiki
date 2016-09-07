
To view detailed Datum information type the following command in R.  This will show you what the abbreviations mean: projInfo(type = "datum")

To view detailed Projection information type the following command in R: projInfo(type = "proj")

To view detailed Ellipsoid information type the following command in R: projInfo(type = "ellps")

Obtain EPSG codes from the [EPSG Geodetic Parameter Registry][6] website.

You will need sp and rgdal libraries to transform coordinate systems.  Here are common codes used in the United States and North Carolina.
 - WGS84 = EPSG: 4326
 - NAD83 = EPSG: 4269
 - NAD83 Zone 17 = EPSG: 26917

When you view the projection information, you will see (if necessary) information including:
  1. Projection (Latitude/Longitude, UTM/Zone, etc.)
  2. Datum
  3. Units
  4. Ellipsoid
 
Once the shapefile is imported use the proj4string(*object*) fucntion or print(proj4string(*object*)) function to read the projection.  If there is no projection or if you use readShapePoly() fucntion, you will get a result of "[[1]] NA."

*THREE WAYS TO SET PROJECTION*
  1. Use proj4string(*object*) <- "+proj=utm +zone=14 +datum=WGS84 +units=m" function
  2. Use proj4string(*object*) <- CRS(+init=epsg:32119") function
  3. To convert between different mapping projections and datums use the spTransform() function.  For example: shpData <- spTransform(states, CRS("+proj=longlat +datum=WGS84")) 

**You can't use the third way if no projection is set...you'd need to use the first or second method.**  **Example code is available in the ["Shapefiles.R"][18] and ["Clip.R"][13] scripts.

You can also remove a projection using    proj4string(*object*) <- NA_character_   function.

*RASTER PROJECTION INFORMATION*

Use the projection(*object*) function to view a raster's projection.

To set a new projection for rasters:

  1. Create a new object and set it to the raster
  2. Use the projectRaster() function.

**Code is in the ["Rasters.R"][16] script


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