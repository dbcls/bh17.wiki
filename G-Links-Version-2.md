[G-Links](http://link.g-language.org) is a rapid gene-centric data aggregation service developed and maintained in Keio University. It will gather information about gene(s) related to some ID given as an input, by converting the query to a UniProt ID and aggregating various information based on the data from UniProt. The current version of G-Links supports quering from a [multitude of databases](http://link.g-language.org/input_list) and generates reports containing data from more than 100 [sources](http://link.g-language.org/output_list).

## Refactoring
The current G-Links implementation requires a local copy of the UniProt database which is not being updated as the developer of G-Links has left our institution. The goal of G-Links version 2 is to remove as much dependency on generating local copies but instead fetching data on the fly and caching them for performance.

A development server has been deployed and is accessible from the base url: http://link.g-language.org/v2/.

Some examples:
- http://link.g-language.org/v2/P38398 # Get information for P38398 (or BRCA1_HUMAN)
- http://link.g-language.org/v2/NC_000913 # Get information for genes from *E.coli*.
- http://link.g-language.org/v2/KO:K00001 # Get information for genes in the K00001 Kegg Orthology classification

### Known Bugs
Currently, the service is unstable for queries that yeild a lot (probably in the order of thounsands) of output. Please try not to put too much pressure for now.

## Smart-ifying
The metadata for G-Links version 2 has been registered to [SmartAPI](http://dev.smart-api.info/registry) and can be used from the [Swagger interface](http://dev.smart-api.info/ui/?url=/api/metadata/ef26413a3480e6facafae94ba44da3d8) provided by SmartAPI.

## Slides
A single slide summary is available [here](https://www.dropbox.com/s/bis0pcdeonebaz9/glinks_biohack2017.pdf?dl=0).