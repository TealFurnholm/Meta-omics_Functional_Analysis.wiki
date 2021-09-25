## MetaCyc
1. log in to metacyc (get a license if not have one already)
2. navigate to pathways: https://www.metacyc.org/META/class-tree?object=Pathways
3. expand all
4. copy all, paste (right click - match destination format) into excel sheet
5. should all be tabbed data, to look like the same hierarchy arrangement on metacyc, stop if not.
6. copy from Excel into EmEditor, select all and type Ctrl+Shift_U (convert to upper case)
7. find   (\S)[\n\r\s]+$   and replace   $1\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@\t@    (use regex option) 
8. copy and paste all back into Excel
9. fill down all empty columns 
 - select all, Find/Select, Go to special, select "blanks", 
 - do/change nothing - just hit "=" and click on the cell above the current cell and hit Ctrl+Enter
 - select all, copy and paste values only (right click -> values)
10. copy each pair of columns (A+B, B+C, C+D) to a new spot, remove duplicates, add to new list with 2 headers "Source" and "Target" columns
11. sort each column A-Z, remove any columns with @ (ie dont have both source and target compounds)
12. countif(A:A,A1) and countif(B:B,B1) in columns C and D - sort column C ascending then column D descending
13. remove duplicates based on column B
14. remove columns C and D, copy Column B into Column C call it "Keywords"
15. copy Keyword column to EmEditor
16. Clean up with regex as follows:
 - replace \W+ with *
 - replace \w+pathway with *
 - replace \w+dependent with *
 - replace type with *
 - replace instance\w+ with *
 - replace again \W+ with *
 - replace ^\*+|\*+$  with nothing
 - replace (\w+)s\b   with $1     (removes plurals)
17. copy and paste back into Column C in excel
**Now the pathways are heirarchical and keywords can be used in vlookup

## IMG BIOSYNTHESIS
This is mostly a repeat of MetaCyc
1. login to: https://img.jgi.doe.gov/cgi-bin/mer/main.cgi
2. go to Find Functions tab - > secondary metabolism
3. copy and paste (right click on a cell - use destination formatting)
4. type Biosynthesis one cell up and to the left of the top most filled cell
5. select all the data
6. proceed as with metacyc step #6 - #11
7. in excel find all " [*]" and replace with nothing, copy keywords to EmEditor
8. check if source equals target =E1=F1 , remove those that are TRUE
9. proceed to step #12-15 of metacyc
10. Clean up with regex as follows:
 - replace \W+ with *
 - replace \d{3,}  with *
 - replace \b\w{1,3}\b  with *
 - replace ^\*+|\*+$  with nothing
 - replace (\w+)s\b   with $1     (removes plurals)
17. copy and paste back into excel
18. copy whole table into EmEditor
19. sort each column by length descending -> rename stupidly long names 
 - !! make sure you rename all instances of that name in the whole table and that your rename is unique (doesn't already exist in the table)
20. copy paste back into Excel
**Now the pathways are heirarchical and keywords can be used in vlookup

## Kegg
1. create a list of K00001-K27000 in a single column
2. map in kegg mapper https://www.genome.jp/kegg-bin/color_pathway_object
3. expand all and copy to EmEditor
4. search for "\[([EC:\d\-\.\s]+).*" and replace with "\t$1"
5. search for "map(0\d\d\d\d)\s(.*)\s\(\d.*" and replace with "\t\t$1\t\t$2"
6. replace all "(\S)\s+$" with "$1\t@\t@\t@\t@\t@\t@"
13. replace all "(\S)\t\t(\S)" with $1\t@\t$2
8. select all and ctrl+shift+U
7. now you should have the map # in column 3, kegg# in column 4, the name in column 5 and ec in column 6
4. go to https://www.kegg.jp/kegg/pathway.html
5. copy all the path info starting with 1. Metabolism
6. paste in EmEditor
7. search for "(0\d\d\d\d)" and replace with \n\t\t$1\t\t
8. search for ^(\d+\.\d+) and replace with \t$1
6. replace all "(\S)\s+$" with "$1\t@\t@\t@\t@\t@\t@"
12. replace all "\t [MRN]" with "\t"
13. replace all "(\S)\t\t(\S)" with $1\t@\t$2
8. select all and ctrl+shift+U
13. move both tables to excel sheets
14. create a new column merge the path ids to the K numbers separated by "_" (else will cause tangles)
14. create a new column and merge the path numbers with their Names separated by "_"
16. fill down as for metacyc
17. use vlookup of the map # before the k #s to fill the two columns of heirarchy and the renamed path#+name before the k numbers 
18. so now in 1 table you should have the heirarchy for kegg pathways
 - 1. METABOLISM	1.0 GLOBAL AND OVERVIEW MAPS	1100_METABOLIC PATHWAYS	1100_K00007	K00007	dalD; D-arabinitol 4-dehydrogenase 	EC:1.1.1.11
19. split into source and target columns as before

