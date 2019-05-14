# GeoDa I18n and L10n Project

## Project Description

GeoDa Internationalization (I18n) and Localization(L10n) project aims to provide an online tool that GeoDa users could help to translate the GeoDa UI to different languages.

For crowdsourcing, we use Google Spreadsheet with the public address [here](here). Anyone can access this spreadsheet, and edit the items of each translation.

Before every GeoDa release, a program will be used to download the spreadsheet, extract edits for verification, and merge valid edits into GeoDa's language packages. 

## Background

One of the most classic tools for I18n and L10n is a Unix tool called Gettext, which is used in this project. There are three file types you usually deal with while working with Gettext.  PO (Portable Object), MO (Machine Object) files and POT (PO Template) file. 

```
I18n
|
├──lang
|   ├──config.ini
|   ├── es
│   |    └── geoda.mo
|   └── zh_CN
│         └── geoda.mo
|
├──profile
│   ├── es.mo
│   └── zh_CN.po
|
└── geoda.pot
```
>The related files can be found under geoda_source_dir/internationalization. 

The above example shows the directory name (e.g. `es/`, `zh_CN/` following the `Locale Code`, which is simply a code that identifies one version of a language. It’s defined following the [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) and [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1) specs: two lower-case letters for the language, optionally followed by an underscore and two upper-case letters identifying the country or regional code.

## Development

Before every GeoDa release, please follow the procedures below to create language packages for GeoDa.

### 1. Get new "to-be-translated" items and updated Google spreadsheet

#### 1.1 Create geoda.pot file from source files

To create a geoda.pot file, one can run the shell script under geoda_source_dir/internationalzation directory:
```Shell
./1_create_geoda_pot.sh
```
This script will go through all the *.cpp and *.h files under geoda_source_dir directory, and extract the strings coded in `_()` macro.
```Shell
# 1_create_geoda_pot.sh
# the first part will use find() command to find _() strings from 
find .. \( -name '*.cpp' -o -name '*.h' \) -not -path "../BuildTools/*" | xargs xgettext -d geoda -s --keyword=_ -p ./ -o geoda.pot
```

#### 1.2 Create xrc.pot file from source files

There are also strings defined in various xrc files (e.g. `menu.xrc`, `dialogs.xrc` etc). There is a python script `gen_po_from_xrc.py` that can be used to create a `xrc.pot` file.

```Shell
python3 2_gen_po_from_xrc.py
```

#### 1.3 Create a .CSV file with new "to-be-translated" items

Get new items by comparing existing PO file (e.g. zh_CN.po, specified using argument --input) with new POT files (geoda.pot and xrc.pot extracted from source code). New msgid with empty msgstr will be written into a new PO file specified by argument --output

```Shell
python3 3_get_diff_PO.py ./geoda.pot ./xrc.pot --input ./pofiles/zh_CN.po --output ./pofiles/new_zh_CN.po
python po2csv.py ./pofiles/new_zh_CN.po ./new_zh_CN.csv
```
#### 1.4 Manually check the new items in .CSV file and update it to Google SpreadSheet


### 2. Use Google spreadsheet to create new PO/MO files for GeoDa language packages

#### 2.1 Manually check the spreadsheet and download the csv file for each language

#### 2.2 Convert .CSV file to .PO file

#### 2.3 Use PoEdit to check .PO files

#### 2.4 Copy .MO files to lang/ directory


### 3. Prepare Google spreadsheet files

The following section describes how the Google spreadsheet is prepared. They should NOT be executed again. 

#### 3.1 Create geoda.pot file from source files

#### 3.2 Create xrc.pot file from source files

#### 3.3 Update existing PO file

Update existing PO file (e.g. zh_CN.po, specified using argument --input) using POT files (geoda.pot and xrc.pot extracted from source code. New msgid with empty msgstr will be added into existing PO file and saved into a new file specified by argument --output')

```Shell
python3 3_updatePO.py ./geoda.pot ./xrc.pot --input ./pofiles/zh_CN.po --output ./pofiles/new_zh_CN.po
```

#### 3.4 Generate .CSV file from PO file

Generate a .CSV file from .PO file, so that we can upload it to Google Spreadsheet. 

**Please not the .CSV file uses the character ` to separate values.**

```Shell
python po2csv.py ./pofiles/new_zh_CN.po ./zh_CN.csv
```