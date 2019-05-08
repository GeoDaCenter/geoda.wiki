##### Table of Contents  
[1. Custom Breaks](#custom_breaks)  
[2. Histogram](#histogram)  
[3. Conditional Map](#conditional_map)  
[4. Conditional Histogram](#conditional_histogram)  
[5. Conditional Scatter plot](#conditional_scatter_plot)  
[6. Correlogram](#Correlogram)  
[7. Time](#Time)  
[8. Weights](#Weights)        
[9. Map](#Map)     
[10. Table](#Table)   
[11. MDS](#MDS)   
[12. PCA](#PCA)   
[13. KMeans/KMedians/KMedoids](#KMeans)  
[14. Precision Setup](#Precision)   
[15. Spatial Join](#SpatialJoin)   
[16. I/O](#IO)                                             
[Special Test Dataset](#Special)

# 16. I/O
<a name="IO"/>

> 1  □ DBF encodings in GeoDa see:https://github.com/GeoDaCenter/geoda/wiki/DBF-encodings-in-GeoDa <br/>


# 15. Spatial Join
<a name="SpatialJoin"/>

Test different cases of "spatial join" and "spatial assign" with different datasets.

> 1 □ Working layer is a polygon-layer, and join layer is a point-layer; Join variable (Spatial Count)<br/>
> 2 □ Working layer is a polygon-layer, and join layer is a point-layer; Join variable, Join Operation(Mean/Median/Standard deviation/Sum)<br/>

If spatial joining a polygon-layer to another polygon-layer, it is possible that a polygon intersects with more than one polygon. In this case, a warning message should be raised that spatial objects being counted more than once.

> 3 □ Working layer is a polygon-layer, and join layer is a polygon-layer; Join variable (Spatial Count)<br/>
> 4 □ Working layer is a polygon-layer, and join layer is a polygon-layer; Join variable, Join Operation(Mean/Median/Standard deviation/Sum)<br/>

Spatial assign case: 

> 5 □ Working layer is a point-layer, and join layer is a polygon-layer; Select ID variable (optional) sequential ids will be used. -- the id of the polygon will be assigned to the point if point intersects with this polygon<br/>

# 14. Precion Setup
<a name="Precision"/>

By default, "false precision" will be ignored when display numbers in GeoDa. However, users should be able to set display precision of numbers manually. <br/>

Try to (1) set display precision and (2) set display precision on axes on following maps and plots
Check and uncheck "Always using fixed-point notation" will apply on integer numbers (e.g. 14 -> 14.00) <br/>

> 1 □ Scatter plot <br/>
> 2 □ Box plot <br/>
In Histogram, check if "#obs" are displayed as integers and "Display Precision setup" have NO impact on it.
> 3 □ Histogram plot <br/>
> 4 □ Scatter plot matrix <br/>
> 5 □ Bubble chart <br/>
> 6 □ PCP chart <br/>
> 7 □ Conditional Map <br/>
> 8 □ Conditional Histogram <br/>
> 9 □ Conditional scatter plot <br/>
> 10 □ Correlogram <br/>


# 13. KMeans/KMedians/KMedoids
<a name="KMeans"/>

> 1 □ Use geometric centroids (should be disabled table-only dataset) <br/>
> 2 □ Number of Clusters: (should be less than the # of obs.) <br/>
> 3 □ Distance Function (Euclidean/Manhattan) <br/>
> 4 □ Minimum Bound: After check the box, user should be able to select a variable (e.g. population), and using 
slider bar to set value as a minimum bound of a cluster<br/>
> 5 □ Transformation: (Raw/Demean/Standardize Z/Standardize MAD)<br/>
> 6 □ Initialization Method: KMeans++/Random (should expect different clustering results if iteration is low e.g. 1) <br/>

> 7 □ Initialization Re-runs: <br/>
> 8 □ Use specified seed (use can replicate results using specified seed) <br/>
> 9 □ Maximum iterations:  <br/>
> 10 □ Save Cluster in Field<br/>
> 11 □ Summary <br/>

# 12. PCA
<a name="PCA"/>

Please also try time-grouped variable and variable with NULL values
> 1 □ Method: SVD / Eigen <br/>
> 2 □ Transformation: (Raw/Demean/Standardize Z/Standardize MAD)<br/>
> 3 □ Components (after "run" button, user should be able to select number of component.<br/>
> 4 □ Save (PC# information dialog should be poped up)<br/>

# 11. MDS
<a name="MDS"/>

> 1 □ Use Power Iteration (checkbox)<br/>
> 2 □ # Max Iteration <br/>
> 3 □ Distance Function (Euclidean/Manhattan)<br/>
> 4 □ Transformamtion: (Raw/Demean/Standardize Z/Standardize MAD)<br/>
> 5 □ MDS Save Results<br/>
> 6 □ MDS Plot -> Create Weights<br/>


# 10. Table 
<a name="Table"/>

> 1 □ Aggregate <br/>
> 2 □ Merge <br/>
> 2.1 □ merge a CSV file with a field name that is duplicated in original CSV file<br/>
> 3 □ Selection Tool<br/>
> 4 □ Invert Selection<br/>
> 5 □ Clear Selection<br/>
> 6 □ Save Selection<br/>
> 7 □ Move Selection to Top<br/>
> 8 □ Calculator<br/>
> 9 □ Add Variable<br/>
> 10 □ Delete Variable<br/>
> 11 □ Edit Variable Properties<br/>
> 12 □ Encode<br/>

> 13 □ make sure field name can be changed to upper/lower case, e.g. ID->id or id->ID<br/>
> 14 □ make sure no duplicate field name (case insensitive e.g. ID and id) can be added in a table<br/>

> 15 □ make sure change field positions will be updated in variable selection dialog as well<br/>

Special test cases
> 16 □ a CSV file with duplicated field names<br/>

# 9. Map<a name="Map"/>

#### Thematic Map
Thematic map can be created using  "Map" menu, or using right click menu "Change Current Map Type"

> 1 □ Quantile <br/>
> 2 □ Percentile <br/>
> 3 □ Box map (hinge=1.5)<br/>
> 4 □ Box map (hinge=3.0)<br/>
> 5 □ Standard deviation<br/>
> 6 □ Standard deviation<br/>
> 7 □ Unique values<br/>
> 8 □ Colocation map (Note: right click menu in colocation map doesn't hava "Change Current Map Type" option) <br/>
> 9 □ Natural breaks<br/>
> 10 □ Equal intervals<br/>
> 11 □ Custom breaks (see [Custom Breaks](#custom_breaks) test-cases)<br/> 
> 12 □ Save Categories <br/>

> 13 □ Rates->Raw Rates<br/>
> 14 □ Rates->Excess Risk< <br/>
> 15 □ Rates->Empirical Bayes <br/>
> 16 □ Rates->Spatial Rates  <br/>
> 17 □ Rates->Spatial Empirical Bayes<br/>
> 18 □ Save Rates <br/>

> 19 □ Themeless <br/>

> 20 □ Connectivity (If no weights available, "No Weights Found" dialog should be shown.)<br/>

> 21 □ Shape Centers->Add mean centers to Table <br/>
> 22 □ Shape Centers->Add Centroids to Table <br/>
> 23 □ Shape Centers->Display mean centers <br/>
> 24 □ Shape Centers->Display centroids  <br/>
> 25 □ Shape Centers->Save mean centers <br/>
> 26 □ Shape Centers->Save centroids  <br/>

Thiessen polygons should only work on points data. 
Test Data:
```
https://github.com/GeoDaCenter/geoda/issues/1747
```

> 27 □ Thiessen Polygons->Display Thiessen Polygons <br/>
> 28 □ Thiessen Polygons->Save Thiessen Polygons <br/>
> 29 □ Thiessen Polygons->Save Duplicated Thiessen Polygons To Table <br/>

When saving duplicated Thiessen polygons to table, e.g. row 2,4,8,9 are duplicated, 
then row 4,8,9  will be marked with value 2 in a newly created column (e.g. DUP_IDS).
So that user can simply select empty values in DUP_IDS column to export a dataset without 
duplications.

#### Legend

> 30 □ Right Click on title->Set Display Precision (of text in legend)<br/>
> 31 □ Right Click on title->Use Scientific Notation(of text in legend)<br/>
> 32 □ Right Click on title->Legend Background Color<br/>
> 33 □ Right Click on title->Copy Legend to Clipboard<br/>
> 34 □ Right Click on Color block ->Fill Color for ... (change fill color of a category) <br/>
> 35 □ Right Click on Color block ->Outline Color for ... (change outline color of a category) <br/>
> 36 □ Double Click on Color block should highlight related observations in map/plot<br/>

When creating a Hierarchical Map, there is an internal (in-memory) weight being created for visualizing connections between header-quarter(root) and members. Please check if this internal weights not being listed in weights manager or other dialogs (e.g. variable selection dialog (LISA etc.), regression dialog).

> 37 □ Map->Hierarchical Map <br/>

# 8. Weights <a name="Weights"/>

### 8.1 Weights Manager
> 1 □ Create Button <br/>
> 2 □ Load Button <br/>
> 3 □ Remove Button <br/>
> 4 □ Weights Interaction Button <br/>
> 5 □ Weights Union Button <br/>
> 6 □ Histogram Button <br/>
> 7 □ Connectivity Map Button <br/>
> 8 □ Connectivity Graph Button <br/>

### 8.2 Weights Creation Dialog

When creating a weights file, check if its meta-data in Weights Manager dialog, as 
well as its Histogram, Connectivity Map, and Connectivity Graph. When create a 
GeoDa project (.gda) file, the meta-data of weights files should be saved in .gda project
file. 

#### Contiguity Weight
> 9 □  Select ID Variable: dropdown list (check if duplicated values detected)<br/>
> 10 □  Add ID Variable... button (check table for newly created ID variable) <br/>
> 11 □  Queen contiguity/Rook contiguity (choose one option), save a weights file <br/>
> 12 □  Order of contiguity 1 - 2 - 3 - 4, save a weights file <br/>
> 13 □  Include lower orders (check to work), save a weights file <br/>
> 14 □  Precision threshold (using NYC data in Sample Data), save a weights file<br/>

#### Distance Weight
Use lab [Distance-Based Spatial Weights](http://geodacenter.github.io/workbook/4b_dist_weights/lab4b.html) to verify 
the 
correctnes of weights 
creation.
> 15 □  X-coordinate variable and Y-coordinate variable (Centroids/Mean centers/variables e.g. x/y or lat/lng)<br/>
> 16 □  Distance metric (Euclidean/Arc mile/Arc km)<br/>
> 17 □  Distance Band: bandwidth input, and bandwidth sliding bar, save a weights file<br/>
> 18 □  check "use inverse distance" and "power" value, save a weights file<br/>

> 19 □  K-Nearest neighbors: change "Number of neighbors", save a weights file<br/>
> 20 □  K-Nearest neighbors:  check "Use inverse distance?", save a weights file<br/>
> 21 □  K-Nearest neighbors:  set Power value for inverse distance, save a weights file<br/>

> 22 □  Adaptive Kernel: select kernel function (Uniform/Triangular/Epanechnikov/Quartic/Gaussian), save a weights file<br/>
> 23 □  Adaptive Kernel: check "Diagonal weights=1" or "Apply kernel to diagonal weights", save a weights file<br/>
> 24 □  Adaptive Kernel: check "Specify bandwidth", change sliding value , save a weights file<br/>
> 25 □  Adaptive Kernel: check "Adaptive bandwidth", change "number of neighbors", save a weights file<br/>
> 26 □  Adaptive Kernel: check "Use max knn distance as bandwidth", share the same value of "number of neighbors", save a weights file<br/>

### 8.3 Social Weight

Use "Distance Weight" tab, and choose "Variables" instead of "Geometric centroids"

> 27 □  When switch between "Geometric centroids" and "Variables", the bandwidth "values" and related sliding bar should be updated. Re-open "Weights File Creation" dialog, should keep previous inputs.<br/>
> 28 □  Select one or more-than-one variables <br/>
> 29 □  Select "Transformation" option (Raw/Demean/Standardize Z/Standardize MAD)<br/>
> 30 □  Replicate the above cases 16-26<br/>
 

#### Use Weights in Map
> 31 □  Map->Rate Calculated Map->Spatial Rate<br/>
> 32 □  Map->Rate Calculated Map->Spatial Empirical Bayes<br/>
> 32 □  In map window(right click menu)->Connectivity->Show Selection and neighbors: mouse over on map, the hover object and its neighbors should be highlighted. <br/>
> 33 □  In map window(right click menu)->Connectivity->Show Graph: mouse click on map, the hover object and its neighbors should be highlighted with connection edges. <br/>

> 34 □ Space->Univariate Moran's I                      </br>
> 35 □ Space->Bivariate Moran's I                       </br>
> 36 □ Space->Differential Moran's I      </br>
> 37 □ Space->Moran's I with EB Rate       </br>

> 38 □ Space->Univariate Local Moran's I</br>
> 39 □ Space->Bivariate Local Moran's I</br>
> 40 □ Space->Differential Local Moran's I</br>
> 41 □ Space->Local Moran's I with EB Rate</br>

> 42 □ Space->Local G </br>
> 43 □ Space->Local G* </br>

> 44 □ Space->Univariate Local Join Count</br>
> 45 □ Space->Bivariate Local Join Count</br>
> 46 □ Space->Multivariate Local Join Count</br>

> 47 □ Space->Univariate Local Geary</br>
> 48 □ Space->Multivariate Local Geary</br>

#### Use Weights in Clusters 

GeoDa can save "Spanning Tree" as a weights file. When running following test cases, 
the "Spanning Tree" weights should be successfully loaded in Weights Manager.

> 49 □ Clusters->Skater (run Skater, and "Save Spanning Tree" as a weights file) </br>
> 50 □ Clusters->Redcap (run Redcap, and "Save Spanning Tree" as a weights file) </br>
> 51 □ Clusters->Maxp (run Maxp) </br>

#### Use Weights in Regression

> 52 □ Regression Dialog: after specify Y and X, check Weights File. 
The regression report should contains DIAGNOSTICS FOR SPATIAL DEPENDENCE </br>
> 52 □ Regression Dialog: after specify Y and X, check Weights File. The regression report should contains DIAGNOSTICS FOR SPATIAL DEPENDENCE</br>
> 53 □ Regression Dialog: after specify Y, X and weights. Check "Spatial Lag" option. Run results should contains a 
SPATAIL LAG MODEL </br>
> 54 □ Regression Dialog: after specify Y, X and weights. Check "Spatial Error" option. Run results should contains a 
SPATAIL ERROR MODEL </br>

#### Special test dataset for weights creation

> 55 □ Points data with invalid geometry entry https://github.com/GeoDaCenter/geoda/files/2574648/Archive.zip </br>

# 7. Time <a name="Time"/>

### Time Editor

> 1 □ Double click to select "Ungrouped Variables" to "Variables to include" List <br/>
> 2 □ Click `>` button to move selected "Ungrouped Variables" to "Variables to include" List <br/>
> 3 □ Click `<` button to move selected "Variables to include" back to "Ungrouped Variables" List <br/>
> 4 □ "Variables to include" List: Double Click->Edit Time <br/>
> 5 □ "Variables to include" List: Right Click->Add Time <br/>
> 6 □ "Variables to include" List: Right Click->Remove Time <br/>
> 9 □ Click "Move Up" button to change the order of "variables to include"<br/>
> 10 □ Click "Move Down" button to change the order of "variables to include"<br/>
> 11 □ Click `>` button to create "Grouped Variables" <br/>
> 12 □ Click `<` button to remove a created "Grouped Variables" <br/>
> 13 □ Manually Edit Group "Name"<br/>
> 14 □ Save Space-Time Table/Weights button<br/>

'''
E.g. using NYC dataset, create grouped variable
rent: rent2002, rent2005, rent2008
yrhom: yrhom2002, yrhom2005, yrhom2008
'''

> 15 □ GeoDa Menu: File->Save Project to save time variable definitions in .gda file<br/>
> 16 □ Load Space-Time Definition button from .gda Project file<br/>

### Maps using Time variable

> 17 □ Check all thematic maps using time-variable <br/>
> 18 □ Using "Time Player" to update the time-variable in map window <br/>

Pay attention to the map using more than one time-variables (e.g. Cartogram): when change "current time" in "Time Player", the time-variables should keep time "difference". For example, Cartogram using circle size "rent-2002" and circle color "yrh-2005". When "current time" changes from 2002 to 2005, the Cartogram should update its variable: cirle size "rent-2005" and circle color "yrh-2008"

### Plots using Time variable

> 19 □ Check all plots using time-variable <br/>
> 20 □ Using "Time Player" to update the time-variable in plot window <br/>

### Table with Time Variable

> 21 □ Change cell value in Time variable <br/>
> 22 □ Delete Time variable in Table <br/>
> 23 □ Selection Tool with Time variable<br/>
> 24 □ Calculator with Time variable <br/>

### Clusters with Time Variable

> 25 □ Check Time variable works in all Cluster methods <br/>

### Space with Time Variable

> 26 □ Global Moran with Time variable <br/>
> 27 □ Local Moran with Time variable <br/>
> 28 □ Local G with Time variable <br/>
> 29 □ Local Join Count with Time variable <br/>
> 30 □ Local Geary with Time variable <br/>
> 31 □ Correlogram with Time variable <br/>
> 32 □ Average Chart with Time variable <br/>

> 33 □ Regression with Time variable <br/>

# 6. Correlogram <a name="Correlogram"/>

### Correlogram Parameters Dialog

> 1 □ Variable<br/>
> 2 □ Distance (Eudlidean/Arc mile/Arc km)<br/>
> 3 □ Number Bins: (1-100)<br/>
> 4 □ Max Distance: (1-100)<br/>
> 5 □ Max Distance Sliding bar <br/>
> 6 □ All Pairs <br/>
> 7 □ Random Sample <br/>
> 8 □ Sample Size <br/>
> 9 □ Use specified seed <br/>
> 10 □ Change seed button<br/>
> 11 □ Help button<br/>

> 12 □ Create a time-grouped variable and select "Time" period<br/>

### Correlogram Plot Menu

> 13 □ Change Parameter <br/>
> 14 □ Edit LOWESS Parameter <br/>
> 15 □ View->Set Display Precision (applies on Statistics) <br/>
> 16 □ View->Set Display Precision on Axes <br/>
> 17 □ View->Display Statistics <br/>
> 18 □ View->Save Results <br/>

### Correlogram Plot 

> 19 □ Select and Click on point(s) (update text on status bar)<br/>
> 20 □ Select on Histogram (no linking to other plots/maps is expected)<br/>



# 5. Conditional Scatter plot
<a name="conditional_scatter_plot"/>

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Map Theme (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Map Theme (one selection) <br/>


# 4. Conditional Histogram
<a name="conditional_histogram"/>

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Histogram Variable (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Histogram Variable (one selection)


# 3. Conditional Map
<a name="conditional_map"/>

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Map Theme (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Map Theme (one selection)

# 2. Histogram
<a name="histogram"/>

### Histogram Classification

> □ **Check if any "Custom Breaks" rendered correctly on canvas**
```
E.g. Histogram: Crm_prp and "Custom Breaks": Crm_prs
```

### Intervals
> □ Choose Intervals `# of Intervals should be >= 1 and <= # of obs.`

### View
> □ Display Statistics<br/>
> □ Set Display Precision (after check "Display Statistics")<br/>
> □ Set Display Precision on Axes 


# 1. Custom Breaks <a name="custom_breaks"/>

## 1.1 New Custom Breaks

### Category Editor

> 1 □ New<br/>
> 2 □ Edit Title<br/>
> 3 □ Delete<br/>
> 4 □ Assoc. Var.<br/>
> 5 □ Breaks<br/>
> 6 □ Color Scheme<br/>
> 7 □ Categories<br/>
> 8 □ Save Categories to Table<br/>
> 9 □ Automatic Labels<br/>
> 10 □ Manually editing "breaks 1/2/3/.."<br/>
> 11 □ Manually sliding break<br/>
> 12 □ Brushing&Linking Histogram

### Maps

13 Map->Change Current MapType ->Custom Breaks -> Create New Custom
> □ for a themeless map, Variable Settings dialog will be prompted to select variable, then category editor will be created using selected variable, "quantile" breaks, "sequential" color scheme, and "5" categories<br/>
> □ for a thematic map, make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

14 Cartogram->Classification Themes ->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

15 Bubble Chart ->Classification Themes ->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

16 Conditional Map ->Map Color Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

17 Conditional Map ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

18 Conditional Map ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

19 Conditional Histogram ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

20 Conditional Histogram ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

21 Conditional Scatter Plot ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

22 Conditional Scatter Plot ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

### Plots

23 Histogram ->Histogram Classification ->Create New Custom
> □ make sure the default category editor is created from current plot<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current plot

24 Parallel Coordinate Plot ->Classification Themes ->Create New Custom
> □ make sure the default category editor is created from current plot<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current plot

## 1.2 Use existing "Custom Breaks"
```
Suppose we have a custom breaks named "Custom_breaks_1"
```
### maps
25 GeoDa Menu->Map->Custom Breaks->Custom_breaks_1
> □  should pop-up variable selection dialog, and default variable is defined in Category Editor and category "Custom_breaks_1" will be loaded automatically

26 Map window -> thematic map (e.g. box map) ->Change Map Type->Custom Breaks->Custom_breaks_1
> □  check if Custom_breaks_1 breaks will replace breaks in existing thematic map

27 Cartogram->Classification Themes ->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in current Cartogram

28 Bubble Chart ->Classification Themes ->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current bubble chart

29 Conditional Map ->Map Color Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

30 Conditional Map ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

31 Conditional Map ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

32 Conditional Histogram ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Histogram

33 Conditional Histogram ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Histogram

34 Conditional Scatter Plot ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Scatter Plot 

35 Conditional Scatter Plot ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Scatter Plot 

### Project file (.gda)
> 36 □ GeoDa Menu->File->Save Project should save "Custom_breaks_1" meta-data in the .gda project file<br/>
> 37 □ GeoDa Menu->File->Open Project (or Drag-n-drop .gda file) should load "Custom_breaks_1" in Category Editor 
dialog; and also can be used in maps and plots
 
### plots

Histogram ->Histogram Classification ->Create New Custom
> 38 □ make sure the "Custom_breaks_1" category can be used in current plot<br/>

Parallel Coordinate Plot ->Classification Themes ->Create New Custom
> 39 □ make sure the "Custom_breaks_1" category can be used in current plot<br/>

# Special Test Dataset
<a name="Special"/>

> 1 □ Points data with invalid geometry entry https://github.com/GeoDaCenter/geoda/files/2574648/Archive.zip
