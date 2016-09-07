The primary benefits of using GeoJSON is that it is a JavaScript object with geographic data.  Also, leaflet is designed to work natively with GeoJSON.  Users can convert a shapefile to a GeoJSON file using QGIS or in R.  To convert in QGIS, right click on layer and select Save As.  Change the file type to GeoJSON and save the new layer.

To convert a shapefile to a GeoJSON file in R, first load tmap and geojsonio libraries.  Then write the following steps:

   1. Name object and use read_shape() function.  For example:   shp = read_shape("file location.shp") 
   2. Plot "shp" object using qtm expression.  qtm is the tmap's version of plotting a map. For example:   qtm(shp)
   3. Use the geojson_write() function with the following code in the function (*current file extension*,  file = "*file path*").  For example geojson_write(shp, file = "D:/tmp/shp.geojson")

To import GeoJSON files in leaflet use the readLines() function.  **Code for GeoJSON conversion is available in ["Shapefile2GeoJSON.R"][17] script and the GeoJSON example in leaflet is available in the ["GeoJSON.R"][24] script.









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