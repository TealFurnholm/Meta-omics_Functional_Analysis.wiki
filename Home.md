## Welcome to the -Omic_Functional_Analysis wiki!

### The thing about gene/function/spectra annotations is that they stink! 
* Scenario 1: You have a gene: "hypothetical protein" but the gene has a function "Arachidonate 5-lipoxygenase"
* Scenario 2: Your gene "formaldehyde dehydrogenase" but no functional id
* Scenario 3: Your gene "DTDP-GLUCOSE-DERIVED O-ANTIGEN BIOSYNTHESIS" but the function ID is "DTDP-4-DEHYDRO-6-DEOXYGLUCOSE REDUCTASE"
* Scenario 4: Gene 1 from E. coli "GLUCOSE-DERIVED O-ANTIGEN BIOSYNTHESIS" and gene 2 from Salmonella "WBNK; BIOSYNTHESIS OF O-ANTIGEN" 

Now say you want to summarize some sort of quantitative data or get gene counts per function, but only a small portion of the genes will have functional ids, and (as seen above) you can't directly compare gene names to either other gene names or to other functions. What's left? KEYWORDS.

Lucky for you, I've put together some very comprehensive lists of functions, and combined some collections from different functional databases into hierarchical categories/pathways so you can visually see and compare what the functions are doing. If you used my pipeline, or get the data ordered in Excel as needed - you can also see WHO/WHICH organism(s), host or microbe, is contributing that function.

To do the analysis:
1. Format your data (get it into the right columns)
2. Fix your gene/function names (get rid of junk that will mess up the keyword search)
3. Summarize counts and/or quantitative data for the keywords
4. (optional) Graph out data

So yeah, it still isn't perfect. Really, we need a government agency and a team of dedicated people to go through and fix and unify all the gene/function/compound names in the NCBI/JGI - public/grant funded databases. Until someone puts me in charge of that, we'll have to make do.