## Welcome to the KB-DataFest-2017-linking-data wiki!

The goal of our subgroup was to integrate character data from Phenoscape to museum specimen data, which would allow us to link phenotypes to geographic location, images, and other metadata. Our initial target was to connect specimen and taxon information from [iDigBio](https://www.idigbio.org/) to Phenoscape character matrices. 

Team members
* Martha Kandziora
* Matt Collins
* Rebecca Tarvin
* Wasila Dahdul

## What we did

1. Matching specimen information from Phenoscape and iDigBio. We first attempted to link the specimen identifiers for taxa recorded in Phenoscape to link phenotypes directly to specimens in iDigBio. This was a little successful with about 3000 of 12000 records being linked. A [Jupyter notebook](https://github.com/phenoscape/KB-DataFest-2017-linking-data/blob/master/Phenoscape_to_iDigBio.ipynb) describes the linking and outcomes. We decided instead to match on taxa in Phenoscape's character matrices (see 2, below), and display available specimens from iDigbio for these taxa.

2. Next, we obtained two synthetic presence/absence matrices using Phenoscape's [OntoTrace](http://kb.phenoscape.org/#/ontotrace) tool for paired fins (3 characters and 3,047 taxa) and forelimb phenotypes (11 characters, 857 taxa). The data for these matricies has been uploaded to the [data directory](https://github.com/phenoscape/KB-DataFest-2017-linking-data/tree/master/data).

3. We then merged taxon information from iDigBio to taxa from the character matrices, using x,y, and z using infrastructure from [GUODA](http://guoda.bio/jupyter/) in a [Python Jupyter notebook](https://github.com/phenoscape/KB-DataFest-2017-linking-data/blob/master/Build_Specimen_List_by_Taxonomy.ipynb). The full dataset was about 250MB so it is [available from a web server](http://elk.acis.ufl.edu/pheno_specimen_with_chars.csv.gz) and not the github repo.

4. We developed the [PhenoMap browser](https://github.com/phenoscape/KB-DataFest-2017-linking-data/tree/master/phenomap) using the Shiny app R package, which integrates data on specimens, distributions, taxa, and characters. It displays three panels:
* Map with pick lists for taxa and characters. Selecting multiple taxa displays the set characters shared by all.
* Phylogeny browser that displays character and specimen data available for tips.
* Heatmap that displays the counts of specimens for a chosen taxon (genus), and the counts of specimens characters for character and taxon combination. 

## Outcomes and Conclusions

## For Next Time

1. When data is entered into Pehnoscape, use a true GUID to identify specimens similar to how ontological terms are identified with GUIDs. [iDigBio's](https://www.idigbio.org/content/guid-guide-data-providers-0) or [GBIF's](https://www.gbif.org/document/80575/a-beginners-guide-to-persistent-identifiers) GUID document is a good guide that museum collections are following. The Darwin Core [occurrenceID](https://terms.tdwg.org/wiki/dwc:occurrenceID) field (despite the weak guidance in the documentation is actually implemented as a GUID by most people) is likely the best GUID.
1. Decide at what taxonomic level people want to see this information at. Phenoscape's data is mostly at the family to species level. Do higher levels like order make sense? If so, the full taxonomy from iDigBio (or elsewhere) will need to be preserved when formatting the data.
1. Decide whether to allow users to view the specimens that match between Phenoscape and iDigBio. Though sparse in number, this would allow a user to view the geographic distributions of specimens directly referenced by an author in a species description or phylogenetic analysis, relative to all specimens available and their distributions from iDigBio.