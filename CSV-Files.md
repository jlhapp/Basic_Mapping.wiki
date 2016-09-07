#CSV Files
In order to add xy information from a csv file, you need to have x, y coordinates in the csv file, separating the x and y coordinates into two columns.  Import the csv file into R using read.csv("file location and extension").  To view all of the data and column headings, use the print() function.  To view the first three rows of data use the head function.  For example: head(*object name*, 3)

There are two ways to map csv files into points on a map: using ggmap or using leaflet.

*Using leaflet:*

  1. Read the csv file and load the leaflet library.
  2. Use cbind function to combine lat/long column.  A new data table will be created.
  3. Create a Spatial Points Data Frame and define the projection.  Use SPDF function set the coordinates to the object name created in step 2, set the data to the csv file and proj4string to WGS84.
  4. Use the spTransform function to project to NAD83 UTM17.
  5. Add leaflet and markers.

**Code is available in ["csv2leaflet.R"][21] script and you will get a result like this:

![csv](https://cloud.githubusercontent.com/assets/20543318/17519129/9ac0e95c-5e18-11e6-9cc6-daf8cc0d138a.JPG)

*Using ggmap to display x,y coordinates on top of a Google map:*
  1. Geocode the center of a map.  *object1* <- geocode("North Carolina")
  2. Map the geocoded point and set zoom level.  *object2* <- get_map((*object1*), zoom = 7)
  3. Set bounding box using goeocded map.
  4. Get the Stamenmap using the bounding box.
  5. Use the created map in ggmap and add the UNC table using the "geo_point" expression.  You must have (data = *your table*, aes(x=*x column name*, y=*y column name*), color="*color*")

**Code is on ["csv.R"][20] script and you will get a result like this:
![csv2](https://cloud.githubusercontent.com/assets/20543318/17521919/239a0ccc-5e23-11e6-8ae2-2b9e2a657216.jpeg)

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
