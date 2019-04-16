##### Table of Contents  
[1. Custom Breaks](#custom_breaks)  
[2. Histogram](#histogram)  
[3. Conditional Map](#conditional_map)  
[4. Conditional Histogram](#conditional_histogram)  
[5. Conditional Scatter plot](#conditional_scatter_plot)  
[6. Correlogram](#Correlogram)  
[7. Time](#Time)
[8. Weights](#Weights)

# 8. Weights <a name="Weights"/>

### Weights Manager
> 1 □ Create Button <br/>
> 2 □ Load Button <br/>
> 3 □ Remove Button <br/>
> 4 □ Weights Interaction Button <br/>
> 5 □ Weights Union Button <br/>
> 6 □ Histogram Button <br/>
> 7 □ Connectivity Map Button <br/>
> 8 □ Connectivity Graph Button <br/>

### Weights Creation Dialog
> 9 □  <br/>
> 10 □  <br/>
> 11 □  <br/>
> 9 □  <br/>
> 9 □  <br/>
> 9 □  <br/>
> 9 □  <br/>

### Use Weights in Map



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

> □ Variable<br/>
> □ Distance (Eudlidean/Arc mile/Arc km)<br/>
> □ Number Bins: (1-100)<br/>
> □ Max Distance: (1-100)<br/>
> □ Max Distance Sliding bar <br/>
> □ All Pairs <br/>
> □ Random Sample <br/>
> □ Sample Size <br/>
> □ Use specified seed <br/>
> □ Change seed button<br/>
> □ Help button<br/>

> □ Create a time-grouped variable and select "Time" period<br/>

### Correlogram Plot Menu

> □ Change Parameter <br/>
> □ Edit LOWESS Parameter <br/>
> □ View->Set Display Precision (applies on Statistics) <br/>
> □ View->Set Display Precision on Axes <br/>
> □ View->Display Statistics <br/>
> □ View->Save Results <br/>

### Correlogram Plot 

> □ Select and Click on point(s) (update text on status bar)<br/>
> □ Select on Histogram (no linking to other plots/maps is expected)<br/>

# 1. Custom Breaks <a name="custom_breaks"/>

## 1.1 New Custom Breaks

### 1.1.1 Category Editor

> □ New<br/>
> □ Edit Title<br/>
> □ Delete<br/>
> □ Assoc. Var.<br/>
> □ Breaks<br/>
> □ Color Scheme<br/>
> □ Categories<br/>
> □ Save Categories to Table<br/>
> □ Automatic Labels<br/>
> □ Manually editing "breaks 1/2/3/.."<br/>
> □ Manually sliding break<br/>
> □ Brushing&Linking Histogram

### 1.1.2 Maps

1. Map->Change Current MapType ->Custom Breaks -> Create New Custom
> □ for a themeless map, Variable Settings dialog will be prompted to select variable, then category editor will be created using selected variable, "quantile" breaks, "sequential" color scheme, and "5" categories<br/>
> □ for a thematic map, make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

2. Cartogram->Classification Themes ->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

3. Bubble Chart ->Classification Themes ->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

4. Conditional Map ->Map Color Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

5. Conditional Map ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

6. Conditional Map ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

7. Conditional Histogram ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

8. Conditional Histogram ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

9. Conditional Scatter Plot ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

10. Conditional Scatter Plot ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

### 1.1.3 Plots

1. Histogram ->Histogram Classification ->Create New Custom
> □ make sure the default category editor is created from current plot<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current plot

2. Parallel Coordinate Plot ->Classification Themes ->Create New Custom
> □ make sure the default category editor is created from current plot<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current plot

## 1.2 Use existing "Custom Breaks"
```
Suppose we have a custom breaks named "Custom_breaks_1"
```
### maps
1. GeoDa Menu->Map->Custom Breaks->Custom_breaks_1
> □  should pop-up variable selection dialog, and default variable is defined in Category Editor and category "Custom_breaks_1" will be loaded automatically

2. Map window -> thematic map (e.g. box map) ->Change Map Type->Custom Breaks->Custom_breaks_1
> □  check if Custom_breaks_1 breaks will replace breaks in existing thematic map

3. Cartogram->Classification Themes ->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in current Cartogram

4. Bubble Chart ->Classification Themes ->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current bubble chart

5. Conditional Map ->Map Color Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

6. Conditional Map ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

7. Conditional Map ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional map

8. Conditional Histogram ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Histogram

9. Conditional Histogram ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Histogram

10. Conditional Scatter Plot ->Verticle Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Scatter Plot 

11. Conditional Scatter Plot ->Horizontal Bins Classification->Custom Breaks -> "Custom_breaks_1"
>□  check if Custom_breaks_1 breaks will replace breaks in the current conditional Scatter Plot 


### Project file (.gda)
> □ GeoDa Menu->File->Save Project should save "Custom_breaks_1" meta-data in the .gda project file<br/>
> □ GeoDa Menu->File->Open Project (or Drag-n-drop .gda file) should load "Custom_breaks_1" in Category Editor dialog; and also can be used in maps and plots
 
### plots

1. Histogram ->Histogram Classification ->Create New Custom
> □ make sure the "Custom_breaks_1" category can be used in current plot<br/>

2. Parallel Coordinate Plot ->Classification Themes ->Create New Custom
> □ make sure the "Custom_breaks_1" category can be used in current plot<br/>

<a name="histogram"/>
# 2. Histogram

## 2.1 Histogram Classification

> □ **Check if any "Custom Breaks" rendered correctly on canvas**
```
E.g. Histogram: Crm_prp and "Custom Breaks": Crm_prs
```

## 2.2 Intervals
> □ Choose Intervals `# of Intervals should be >= 1 and <= # of obs.`

## 2.3 View
> □ Display Statistics<br/>
> □ Set Display Precision (after check "Display Statistics")<br/>
> □ Set Display Precision on Axes 

<a name="conditional_map"/>

# 3. Conditional Map

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Map Theme (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Map Theme (one selection)

<a name="conditional_histogram"/>

# 4. Conditional Histogram

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Histogram Variable (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Histogram Variable (one selection)

<a name="conditional_scatter_plot"/>

# 5. Conditional Scatter plot

> □ check: Horizontal Cells (empty) Vertical Cells (one selection) Map Theme (one selection)<br/>
> □ check Horizontal Cells (one selection) Vertical Cells (empty) Map Theme (one selection)