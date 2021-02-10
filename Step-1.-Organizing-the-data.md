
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
>    4.+ Gene counts, RPKM, log fold change... etc.

### Keyword Analysis
There are several tabs in the template. Go to one you find interesting.
* Get counts of keywords: 
    1. in the next empty column, name the column "Counts" or something similar
    2. Paste =COUNTIF(data!$B:$B,"*"&$C2&"*") into the second row, just below "Counts"
    3. In the lower right corner, grab the little black square, drag and fill. Or 
* IF you have organism data, get the top organism: 
    1. in the next empty column, name the column "Top Organism" or something similar
    2. Paste =VLOOKUP("*"&C2&"*",data!B:C,2,FALSE) into the second row, just below "Top Organism"




### Function ID Analysis