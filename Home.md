## Welcome to the -Omic_Functional_Analysis wiki!

### The thing about gene/function/spectra annotations is that they stink! 
* Scenario 1: You have a gene: "hypothetical protein" but the gene has a function "Arachidonate 5-lipoxygenase"
* Scenario 2: Your gene "formaldehyde dehydrogenase" but no functional id
* Scenario 3: Your gene "DTDP-GLUCOSE-DERIVED O-ANTIGEN BIOSYNTHESIS" but the function ID is "DTDP-4-DEHYDRO-6-DEOXYGLUCOSE REDUCTASE"
* Scenario 4: Gene 1 from E. coli "GLUCOSE-DERIVED O-ANTIGEN BIOSYNTHESIS" and gene 2 from Salmonella "WBNK; BIOSYNTHESIS OF O-ANTIGEN" but both have the same function id.

How do you determine how many and which functions your sample actually has?! 
How do you summarize and quantify functions (eg reads per function) if you cant directly compare the gene/function names?

Answer: Keywords

Lucky for you, I've put together some very comprehensive lists of function names and function id#s, and have organized them into hierarchical categories/pathways. This way you can visually inspect and compare what the functions are doing between samples. 
If you used my pipeline, you can also see WHO/WHICH organism(s), host or microbe, is contributing that function.

To do the analysis:
1. Format your data (get it into the right columns)
2. Fix your gene/function names (get rid of junk that will mess up the keyword search)
3. Summarize counts and/or quantitative data for the keywords
4. (optional) Graph out data

Of course, this process still isn't perfect. Annotation rates stink, the process is all over the place, the names are inconsistent. Really, we need a government agency and a team of dedicated people to go through and fix and unify all the gene/function/compound names in public databases. 
Until someone puts me in charge of that, we'll have to make do... 

CONTINUE - [input data](https://github.com/TealFurnholm/-Omic_Functional_Analysis/wiki/Step-1.-INPUT-DATA-AND-DO-KEYWORD-SEARCHES)