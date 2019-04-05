
# 1. Custom Breaks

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
> □ for themeless map, Variable Settings dialog will be prompted to select variable, then category editor will be created using selected variable, "quantile" breaks, "sequential" color scheme, and "5" categories<br/>
> □ for thematic map, make sure the default category editor is created from current map<br/>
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

7. Conditional Histgram ->Verticle Bins Classification->Custom Breaks -> Create New Custom
> □ make sure the default category editor is created from current map<br/>
> □ make sure the changes in category editor (new custom breaks) is applied to current map

8. Conditional Histgram ->Horizontal Bins Classification->Custom Breaks -> Create New Custom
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
> □ GeoDa Menu->Map->Custom Breaks->Custom_breaks_1 should pop-up variable selection dialog, and default variable is defined in Category Editor and category "Custom_breaks_1" will be loaded automatically

### Project file (.gda)
> □ GeoDa Menu->File->Save Project should save "Custom_breaks_1" meta-data in the .gda project file<br/>
> □ GeoDa Menu->File->Open Project (or Drag-n-drop .gda file) should load "Custom_breaks_1" in Category Editor dialog; and also can be used in maps and plots
 
### plots

1. Histogram ->Histogram Classification ->Create New Custom
> □ make sure the "Custom_breaks_1" category can be used in current plot<br/>

2. Parallel Coordinate Plot ->Classification Themes ->Create New Custom
> □ make sure the "Custom_breaks_1" category can be used in current plot<br/>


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



