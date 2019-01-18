The Roads/Network features in GeoDa is under development of branch [dev1.9_osm](https://github.com/lixun910/geoda/tree/dev1.9_osm)

[[https://github.com/lixun910/images/blob/master/geoda_road/1.png|alt=octocat|width=100]]

### 1. Basic Road/Network support in GeoDa

In this release (dev1.9_osm), the main purpose is to allow GeoDa to read/write, visualize and analyze road/network dataset. The Road/Network dataset is a collection of LineString or MultiLineString type spatial objects.

> Please see [ESRI doc](http://help.arcgis.com/en/geodatabase/10.0/sdk/arcsde/concepts/geometry/shapes/types.htm) for a definition of **linestring** and **multilinestring** 

![](http://help.arcgis.com/en/geodatabase/10.0/sdk/arcsde/images/lines.jpg)

#### 1.1 Load and visualize Road/Network dataset. 
To load a road/network dataset, one just drag-n-drop related file to GeoDa. For example: one can drag and drop the man_road.shp (Manhattan's road/network data downloaded from OpenStreetMap and in the format of ESRI shapefile, shown in the screenshot below) to GeoDa’s Connect to Datasource dialog. 
[[https://github.com/lixun910/images/blob/master/geoda_road_2.png|width=100]]

Once you load the file in GeoDa, the roads/network will be rendered in a map window. With proper projection information (e.g. a .prj file), one can add a basemap layer (e.g. Carto light) and the road/network will be projected onto selected basemap layer. 

[[https://github.com/lixun910/images/blob/master/geoda_road/3.png|width=100]]

All map operations (e.g. zoom, pan, select etc.), basic file operations (e.g. save, save-as, save-selected-as etc.), and table operations (e.g. spatial join, selection tool etc.) in GeoDa work on road/network data. 

Exploratory analysis in GeoDa can be applied on road/network data with tabular data. GeoDa's brushing and linking provides an exploratory approach to analyze the road/network data. For example, in the screenshot below, a percentile map is created using the "length" field, and the roads with length `<1%` and `1%-10%` are highlighted by shift-clicking on the legends `<1%` and `1%-10%` on the left side of the map window.

[[https://github.com/lixun910/images/blob/master/geoda_road/4.png|width=100]]


#### 1.2 Add a road/network dataset as a new layer & Spatial join

Road/Network dataset can be added as a new layer in GeoDa for visualization and analysis purpose. For example, by click the “+” button on the toolbar in a map window, one can add a road/network dataset. GeoDa will automatically project the road/network to the `working layer` (the first map/dataset loaded in GeoDa) if the projections are different bewteen the layers.
> A **working layer** is the first map or dataset you loaded in GeoDa. It is called working layer, because only the tabular data of working layer can be used to do exploratory data analysis and spatial regression in GeoDa. All other layers loaded later in GeoDa are used for visualization and spatial join only.

[[figure]]

For spatial analysis, one can add a road layer and an area(polygon) data in GeoDa. The polygon data added as a second layer can be used as a reference layer for visualization purpose. Moreover, by applying spatial join on the two layers, one can compute (1) how many roads are in each zip code area, and (2) which road belongs to which area(polygon).

For example, with the Chicago_road.shp file loaded in GeoDa as a working layer, one can load the Chicago community boundary data (polygons) as a second layer. By using Table->Sptial Join, one can select the loaded boundary data and run spatial join to compute which road belongs to which community area in Chicago. The results will be saved as a new column in Chicago_road tabular data. The values in this column represent the id of community area in Chicago.

[[figure]]

If the Chicago community boundary data is the working layer, and Chicago_road.shp file is loaded as a second layer. By using the same Table->Spatial Join feature, one can compute how many roads are within each community area. The results will be saved as a new column in Chicago community boundary data. The integer values in this column indicate the counting of roads in each community area.

[[figure]]

#### 1.3 Save road/network dataset.

At most time, the raw road/network datasets are fetched from OpenStreetMap or Tiger/lines. Those dataset are not fitting perfectly into your research problem or are simply not aligned well with other existing dataset. Using GeoDa, it becomes easy to visualize the raw road/network data. One can do simple query operations on road/network dataset in GeoDa to filter the raw dataset and save the query results to a new dataset for further analysis.

For example, one can select the "residential" type roads, or select the roads that only in certain communities. Then, use menu "File->Save Selected As", one can save selected roads into a new file.

[[figure]]

### 2. Create Weights from Road/Network data

With line dataset, GeoDa can create weights using the basic topology of the roads. Unlike creating weights using point/polygon dataset, when user click “Create” button in “Weights Manager”, a message box will be popup to inform users that 

“GeoDa only creates contiguity weights for line dataset (e.g. in road networks, only connected and intersected road segments will be treated as neighbors”.

Click “Yes” button, a gal weights will be created.

Screen Shot 2019-01-10 at 4.02.47 PM.png

### 3. Points snapping to Road Network.  

Currently, one has to use "Menu->Tools->OpenStreetMap->Snap Points to Roads" to access this feature. I believe we need a new button for all these new road network features. One has to load a points layer besides the loaded road network. The UI is shown below. This feature is close to “Spatial Join”, but more like what I’ve implemented using Carto long time ago (now we have it in GeoDa). Each point will be snapped to a road segment it is close to, then counting how many points are “snapped”.

Screen Shot 2019-01-10 at 4.42.41 PM.png

### 4. Download OSM roads from internet to a Shapefile

This will allow user to download OSM road networks for a given area and saved the roads into a shapefile that can be then used by GeoDa. It uses OSM overpass api to fetch data. The implementation is using C++, so only faster than some python libraries. This will be good start for users who don’t have data in hands. We can extend more features like download administrative area data or even census data.

It can be accessed use “Menu->Tools->OpenStreetMap->Download OSM data”. Currently only “Bounding box” works in this dialog.

Screen Shot 2019-01-10 at 4.51.42 PM.png

### 5. Travel Distance Map

Using downloaded OSM roads dataset, and the dijkstra shortest path algorithm, GeoDa can generate a “travel time heat map”. In this map, the area is divided into small hexagons. Each hexagon will computed a travel cost (in seconds) to a specified “start location” (where the green map marker is). Different color will be assigned to hexagons with different travel cost. User can right click and use “Set Start Location” to get different travel maps. Left click on the map, one can see the shortest path computed by the dijkstra shortest path algorithm.

This is first implemented to verify the dijkstra shortest path algorithm used in “contracts” project to compute large distance matrix. We can see some issues of applying dijikstra shortest path algorithm on OSM roads, which I think is caused by the quality of the OSM roads data, and the inaccurate “speed limit” information. But, it definitely a useful tool to get a sense of the road network and it’s travel time. 
Screen Shot 2019-01-10 at 4.58.24 PM.pngScreen Shot 2019-01-10 at 5.00.22 PM.png
Screen Shot 2019-01-10 at 5.16.47 PM.png

### 6 Compute Travel Distance Matrix

This is the fun part. With more understanding of the road network data and the details of the computation of the travel distance, I realize this task could be completed in a manageable time by constructing an optimized graph structure using the same OSM roads data. For example, using the 46k query points, we can actually simplified some roads by keeping the nodes close to a query point and connect to other roads, and therefore simply the edges and the graph. By doing so, the size of the graph can be 20-30% smaller. This means at least 20-30% performance increase. I also implemented a CPU+GPU hybrid solution for computing distance matrix even faster. The CPU part reuse what Logan use, and the GPU part use a slower algorithm, so the default GPU ratio of the task is set to a small number 0.2.

Now, using the same 46k query points and the road networks data in Chicago (58,357 ways and 274,242 nodes). GeoDa can compute and save the travel distance matrix in about 4 minutes on my mac pro, and about 12 minutes on my laptop macbook. I believe it will run even faster on Luc’s new iMac Pro. Since GeoDa is crossplatform, that means this functionality can be delivered easily to anybody.

Screen Shot 2019-01-10 at 5.08.13 PM.png

Something still under working: GeoDa will need a format to save a large distance matrix (or any other large weights file). I am working on HDF-5 format now.
