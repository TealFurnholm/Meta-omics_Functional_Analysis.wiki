
## To get the keywords to match, we are going to standardize things a bit...

### FIX GENE/COMPOUND/PROTEIN/etc NAMES
* Duplicate your gene/compound/protein names column
* Rename column to Fixed Names
* Copy the Fixed Names column, paste into EmEditor
* In EmEditor, in this order:
> 1. Search for "[\W\d]+" and Replace with " " (just a space)
> 2. Search for "(^\s*[A-Z]{0,4}\s|\s[A-Z]{0,4}\s|\s[A-Z]{0,4}\s*$)" and Replace with " " (just a space)
> 3. Search for "^(\S)" and Replace with " " (add a space to the front end of line)
> 4. Search for "(\S)$" and Replace with " " (add a space to the end of line)
* Select all, copy and paste back into the "Fixed Names" column in Excel

