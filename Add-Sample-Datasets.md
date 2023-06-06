Author: Xun Li

1. In GdaConst.cpp file, add or remove the dataset in the following three vectors:

```c++
const std::vector<wxString> GdaConst::sample_names;
const std::vector<wxString> GdaConst::sample_layer_names;
const std::vector<wxString> GdaConst::sample_datasources;
const std::vector<wxString> GdaConst::sample_meta_urls;
```

2. Edit `samples.sqlite` under BuildTools/CommonDistFiles/web_plugins directory

Using ogr2ogr to append new shapefile to sample.sqlite, e.g.

```shell
ogr2ogr -update -append -f SQLite samples.sqlite -nln "Chicago Community Areas" -a_srs "EPSG:4326" Chicago_2020.shp
```

3. Add thumbnail image for new sample dataset under BuildTools/CommonDistFiles/web_plugins directory

Using template.png with size 220 x 161
Placing watermark-20.png on left corner

4. Add web page for each sample dataset for [GeoDaCenter.github.io/data](https://geodacenter.github.io/data-and-lab/)


