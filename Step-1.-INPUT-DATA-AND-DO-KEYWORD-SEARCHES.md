
### Make a copy of the function analysis template
* https://github.com/TealFurnholm/-Omic_Functional_Analysis/blob/main/Function%20Analysis%20Template.xlsx
* Rename it for your sample/analysis.

### Add your data
* If you used my pipeline, 
    * Open the *.funcs file
    * Right click on the tab name at the bottom
    * Select "Move or Copy", select the renamed template, and make a copy.
    * Close the .funcs file and switch back to the renamed template worksheet
    * Double click on the tab with your data, name the tab "data"
* If you have some other analysis
    * Add your data to a new tab in the renamed template worksheet
    * Double click on the tab with your data, name the tab "data"
    * Organize your data using the following columns - just add the column name if you don't have that data type
>    1. Function ID (K01234, 1.1.1.111, GO:1901574, IPR022998, PF06640, DEHYDROGENASE-RXN, ... etc)
>    2. Gene/compound/function/protein description-name (eg. glutamyl-tRNA synthetase)
>    3. Organism/lineage ( BACTERIA;CYANOBACTERIA;UNCLASSIFIED_CYANOBACTERIA_CLASS;CHROOCOCCALES;MICROCYSTACEAE;MICROCYSTIS )
>    4. additional columns: Gene counts, RPKM, log fold change... etc.

### Keyword Analysis
There are several tabs in the template. Go to one you find interesting.
* Get counts of keywords: 
    1. in the next empty column, name the column "Counts" or something similar
    2. Paste: =COUNTIF(data!$B:$B,"\*"&$C2&"\*") into the second row, just below "Counts"
    3. In the lower right corner, grab the little black square, drag and fill down OR scroll to bottom, hold down shift, click the cell, type CTRL + D 
* Get the sum of quantitative data for your keywords
    1. in the next empty column, name the column "Counts" or something similar
    2. Paste: =SUMIF(data!B:B,"\*"&$C2&"\*",data!D:D)
    3. Fill down as step 3 above

* IF you have organism data, get the top organism for that data: 
    1. in the next empty column, name the column "Top Organism" or something similar
    2. go to the data, sort Z -> A by the first quantitative data column
    3. go back to the function tab and paste: =VLOOKUP("\*"&C2&"\*",data!B:C,2,FALSE) into the second row, just below "Top Organism"
    4. Fill down as step 3 above
    5. to get the value for the top organism, create and name a new column, paste and fill: =VLOOKUP("\*"&C2&"\*",data!B:D,3,FALSE)

Now in the function tab, select all the data (CTRL + A), copy (CTRL + C), right click - paste values

* If you have multiple quantitative data 
    1. Give the new sum column a name, 
    2. As before Paste: =SUMIF(data!B:B,"\*"&$C2&"\*",data!D:D) but replace D:D in data!D:D with whatever column letter has the data you want
    3. Copy and paste values
    4. For organisms, first sort the column of data you just summed above by Z - A (descending) in your data sheet 
    5. repeat the steps as described above, make sure to give the new column a different name eg "Top Organism by RPKM"
    6. copy all and paste values








### Function ID Analysis