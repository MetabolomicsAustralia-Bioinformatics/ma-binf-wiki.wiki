# iPath3

### Basic Usage

iPath3 is a web app which maps compounds of interest (identified with KEGG Ids) onto 4 large metabolic maps of interest: 
1. Metabolism
2. Secondary metabolites
3. Antibiotics
4. Microbial metabolism

The first large map, "metabolism", is of primary interest.

I'm going to go ahead and cheat, and instead drop a link to [iPath's tutorial videos](https://pathways.embl.de/video_tutorial.cgi?p=u) instead. Only the first two ("User interface" and "Map customization") are required; the rest are for your own interest.

Other useful websites that you'll need:
 * [HTML colour codes](https://htmlcolorcodes.com) - websites encode colours with the octothorpe ("#", a.k.a. the "hashtag" for millenials or younger), followed by 6 characters (numbers or letters). Uppercase or lowercase does not matter. e.g. #FF0000 is the primary colour red, #0000FF is the primary colour blue. 
 * [Colorbrewer](http://colorbrewer2.org) - A website which provides colour palettes, in html colour codes, for data visualization purposes. 
 * [KEGG 3 letter species codes](https://www.genome.jp/kegg/catalog/org_list.html) - Each species recorded in KEGG has a 3-letter species code (e.g. `hsa` for homo sapiens, `dme` for drosophila melanogaster). 

Legal note: the developers of ipath3 have agreed to let us freely use iPath3 for our purposes, on the obvious condition that we [cite them](https://doi.org/10.1093/nar/gky299).

### Advanced Usage

* **iPath3 API access** - You can make iPath3 POST requests as described [here](https://pathways.embl.de/tools.cgi). The only available `export_option` is `svg`. This can be done within R's `httr` package, or Python's `HttpRequests` package. The `selection` should be a single `\n`-separated string. 
* If you call pathway enrichment analysis from `MetaboAnalystR`, the main tabular output of analysis is uniquely identified by the common names of pathways, but the named list object that tells you which of your metabolites belong to which pathway is uniquely identified by the KEGG pathway ID. Use the `KEGGREST` package to link pathway names to pathway IDs, which it will do so imperfectly (subject to some spelling errors, e.g. "Glycolysis or Gluconeogenesis" in `MetaboAnalyst` is "Glycolysis / Gluconeogenesis" in KEGG). I'm still looking to see if the KEGG REST API itself can return pathway name-to-ID conversion without having to manually input exceptions. 