# **[Glyco Summary](#summary)**

## Participants
 - Kiyoko F. Aoki-Kinoshita, Masaaki (Marcus) Shiota, Shinichi Higashimoto, Julien Mariethoz, Daisuke Shinmachi, Issaku Yamada, Evan Bolton

## GlyConnect RDFization (Julien, Daisuke, with help from Kiyoko, Issaku, Jerven and Nuria)
- Data model is defined, incl. templates
- Linking to GlyTouCan, Uniprot, Uberon, DiseaseOntology, Pubmed, Cellosaurus
  - Discussed with Jerven express fuzzy glycosylation site by FALDO
  - Discussed with Nuria express disease that related glycan 
  - [figure link](https://drive.google.com/file/d/0B7nGV-AVo-dmTWE4SnExWXNrMlU/view?usp=sharing)
- Scripting converter rdb2rdf

<img src="https://user-images.githubusercontent.com/4487545/30468557-01ebd42a-9a27-11e7-8828-c37626bca14a.png" width="600px">

## SNFG Legend Generator (Shinichi)

SNFG Legend Generator prototype done! [click here](https://rings.glycoinfo.org/snfg_legend_generator/new)
1. Select symbols, options( rows, cols, name format ) 
<img src="https://user-images.githubusercontent.com/18185831/30439675-67af7c12-99af-11e7-9364-c586510e7b91.png" width="500px">

2. Click submit. Legend PowerPoint file download!
<img src="https://user-images.githubusercontent.com/18185831/30467699-8d3a91c0-9a21-11e7-93e7-fec0141a730f.png" width="500px">


## GlyCosmos server setup (Marcus)

- build the website prototype for GlyCosmos Portal with Ruby on Rails
    - User Login system (added social network authentication)
    - GlyComb Repository prototype (able to upload an Excel or CSV file)

## WURCS: Web3 Unique Representation of Carbohydrate Structures
  - Testing MolFileToWURCS software with PubChem (Evan, Issaku)
    - we discussed to see what in PubChem can have a computed WURCS2 string to better support Glycomics.
      - (https://github.com/glycoinfo/MolfileToWURCS2.0/issues)

## Omics integration
### GlycoEpitope (Kiyoko, Shujiro)
 
- now provides links to GlyTouCan [example](http://www.glycoepitope.jp/epitopes/1)

### Immune Epitope Database (IEDB), ChEBI integration (Issaku, Kiyoko)
#### ChEBI ID <-> GlyTouCan ID
1. Download SDFile from ChEBI website
2. Modify SDFile (replace “*, R1, R2, R3, R4, R5, R6” to “R”)
3. SDFile -> WURCS using "MolfileToWURCS" software
4. WURCS -> GlyTouCan ID using GlyTouCan Client CLI (GTCC(http://code.glytoucan.org/system/cli/#glytoucan-client-cli))
  
* Registered structures: 18,067 glycan structures

#### IEDB ID <-> GlyTouCan ID <-> GlycoEpitope ID (Issaku, Kiyoko)
* 1,908 entries were mapped to GlyTouCan IDs.

<img src="https://user-images.githubusercontent.com/2530360/30467555-526d043e-9a20-11e7-9b80-ad95ec95005a.png">

* Among those, 78 GlycoEpitope entries were mapped to 248 IEDB entries (duplicates because same epitopes in different organisms)


### [KEGG Pathways and genes](#KEGGglycopathways) (Kiyoko, with help from Susumu Goto)

- Extracted [33,134 glycoproteins](glycoproteinlist) from UniProt (SPARQL'd entries with Glycosylation annotations)
- [Mapped](KEGGglycoproteins) them to KEGG Genes: [9674 unmapped](KEGGunmapped)
- Extracted the pathways with which the mapped KEGG genes were associated

|Pathway ID | Name |
|----|----|
01100  |Metabolic pathways
01110  |Biosynthesis of secondary metabolites
01130  |Biosynthesis of antibiotics
01200  |Carbon metabolism
01210  |2-Oxocarboxylic acid metabolism
01212  |Fatty acid metabolism
01230  |Biosynthesis of amino acids

### [Reactome pathways and genes](#reactome) (Kiyoko)
- Using the same dataset of glycoproteins from UniProt, mapped to Reactome pathways: 
    - 7446 Genes
    - 1771 Pathways
![Reactome Pathways](https://www.dropbox.com/s/14ypg1zkf26kizl/reactomePathways091817.png?raw=1)

### Analysis of metagenome glycogenes (Kiyoko, Shujiro)

- Shujiro obtained [table](microbeDBglycogenes) of glycogenes and metagenome samples containing them from MicrobeDB.jp
- Used [ClustVis](http://biit.cs.ut.ee/clustvis/) (with some frustration) to cluster the glycogenes and samples
![PCA](https://www.dropbox.com/s/d3zq9nvibtt5uua/clustvisPCA.png?raw=1)
![heatmap](https://www.dropbox.com/s/yxxgi930erszr2y/metagenome_heatmap.png?raw=1)
- Among the results, PCA found, for example, the following samples that were close, both having "Biosynthesis of amino acids" and
"Carbon metabolism" as high-scoring functions:
    - [SRS257021](http://microbedb.jp/MDB/search/?q1=SRS257021&q1_cat=sample&q1_param_srs_id=SRS257021)
    - [SRS265996](http://microbedb.jp/MDB/search/?q1=SRS265996&q1_cat=sample&q1_param_srs_id=SRS265996)
- KO List:
K16153
K00712
K02853
K11936
K05946
K12555
K02844
K03669
K02841
K02843
K05365
K12582
K00721
K16148
K02846
K00703
K02527
K07264
K00748
K03814
K16055
K02851
K00694
K05366
K05367
K00697
K13688
K02852
K03693
K03429
K12982
- These KOs map to the following pathways:

|Pathway ID | Name |
|----|----|
01100  |Metabolic pathways
01110  |Biosynthesis of secondary metabolites

### PubChem integration Plan (Evan, Issaku, Kiyoko)
- add WURCS 2.0 strings into PubChem
- analysis of saccharides to determine definition of "what is a glycan?"


### Noctua (Kiyoko, Seth)

- Discussed with Seth usage of [Noctua](https://github.com/geneontology/noctua) 
- Consider as Glycan-related Pathway editor/visualizer for GlyCosmos

### Lipids (Kiyoko, Jerven)

- Discussed with Jerven possibility of linking with SwissLipids once it is RDFized

### PubAnnotation (Kiyoko, Jin-Dong)

- [GlycoGene DataBase (GGDB)](http://acgg.asia/db/ggdb/) data and PubAnnotation

### Protocols (Kiyoko, Alex)

- [GlycoPOD](http://jcggdb.jp/GlycoPOD/protocolListShow) and SmartProtocols


***


## Day 1

- ### GlycoEpitope links to GlyTouCan done!
- ### Discussed GlyComb development integrating GlyTouCan and jPOST
![Overview screenshot](https://www.dropbox.com/s/jjmcl90tomkpu80/IMG_0802.JPG?raw=1)

- ### Disucussed GlycoSuite RDF development
  - What the relationship each data such as Taxnonomy, Protein, Glycosilation site, Tissue, Structure(glycan) and Disease.
  - How to use D2RQ mapper?

- ### SNFG Legend Generator
  - create Web Page done
  - creating generator docker image  

- ### Immune Epitope Database (IEDB) links to GlyTouCan
  1. download molecular structure (sdfile) from ChEBI ftp-site (ftp://ftp.ebi.ac.uk/pub/databases/chebi/SDF/).
  2. convert to WURCS. 
  - ChEBI SDFile is not standard format, modified atomic symbols (R1, R2, R3, R4, R5, R#).
  - generating WURCS using MolfileToWURCS2.0 (https://github.com/glycoinfo/MolfileToWURCS2.0).

## Day 2

- ### Disucussed GlycoSuite RDF development (daisuke, julien, jerven) 
  - Glycosylation site including in Glycosuite database.
  - We drew position graph for make sample RDF.

  
<img src="https://user-images.githubusercontent.com/4487545/30324048-8bdc0d96-97fa-11e7-9d10-6f23db21b2dc.JPG" width="420px">
<img src="https://user-images.githubusercontent.com/4487545/30324283-721b6658-97fb-11e7-8bcc-cf46288de2f6.JPG" width="420px">

- ### Development sample RDF (Saccharide, Glycosylation site, Protein)

```
@prefix glycan: <http://purl.jp/bio/12/glyco/glycan#> .
@prefix faldo: <http://biohackathon.org/resource/faldo#>.
@prefix glyconnect: <http://biohackathon.org/resource/glyconnect#>.
@prefix gcs: <http://biohackathon.org/resource/glyconnect/structure/>.
@prefix gcgs: <http://biohackathon.org/resource/glyconnect/glycosylation_site/>.
@prefix gcl: <http://biohackathon.org/resource/glyconnect/>.
@prefix gcp: <http://biohackathon.org/resource/protein/>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix up: <http://www.uniprot.org/core/> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .

### Saccharide
gcs:8118 
	a glycan:Saccharide;
	glycan:glycosylates gcgs:730_1424.

gcs:8048 
	a glycan:Saccharide;
	rdfs:seeAlso <https://glytoucan.org/Structures/Glycans/G22208HN>;
	foaf:primaryTopic <https://glytoucan.org/Structures/Glycans/G22208HN>;
	glycan:glycosylates gcgs:730_1424.

gcs:8128 
	a glycan:Saccharide;
	glycan:glycosylates gcgs:730_869.


### Glycosylation_site
gcgs:730_869 
	a glycan:Glycosylation_site;
	faldo:location gcl:730_869.

gcgs:730_1424 
	a glycan:Glycosylation_site;
	faldo:location gcl:730_1424.


### Exact Position.
gcl:730_869 
	a faldo:ExactPosition;
	faldo:position "869"^^xsd:int;
	rdfs:seeAlso <http://www.uniprot.org/blast/?about=P01023[872]>;
	faldo:reference gcp:730.

gcl:730_1424 
	a faldo:ExactPosition;
	faldo:position "1424"^^xsd:int;
	faldo:reference gcp:730.


### Protein
gcp:730 
	a up:Protein;
	rdfs:label "Alpha-2-macroglobulin";
	rdfs:seeAlso <http://purl.uniprot.org/uniprot/P01023>.
```

<img src="https://user-images.githubusercontent.com/4487545/30335134-7efe883e-981c-11e7-9aea-9cec167c3c07.png" width="520px">

- ### SNFG Legend Generator
  - Create Legend Generator docker image done
  - Generator can create PowerPoint file, but all function does not work
  - Sample System deploy at [RINGS2](https://rings.glycoinfo.org/snfg_legend_generator/new)

- ### Immune Epitope Database (IEDB) links to GlyTouCan
  1. convert to WURCS done. 
  2. mapping ChEBI and GlyTouCan done.

## Day 3

- ### Developed fuzzy glycosylation site RDF

```
@prefix glycan: <http://purl.jp/bio/12/glyco/glycan#> .
@prefix faldo: <http://biohackathon.org/resource/faldo#>.
@prefix glyconnect: <http://biohackathon.org/resource/glyconnect#>.
@prefix gcs: <http://biohackathon.org/resource/glyconnect/structure/>.
@prefix gcgs: <http://biohackathon.org/resource/glyconnect/glycosylation_site/>.
@prefix gcl: <http://biohackathon.org/resource/glyconnect/locations/>.
@prefix gclp: <http://biohackathon.org/resource/glyconnect/locations/position/>.
@prefix gcp: <http://biohackathon.org/resource/protein/>.
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix up: <http://www.uniprot.org/core/> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .

## Fuzzy positongg
## one saccharide, some glycosylation site

### Saccharide
gcs:4225 
	a glycan:Saccharide;
	foaf:primaryTopic <https://identifiers.org/G10225UW>;
	rdfs:seeAlso <https://glytoucan.org/Structures/Glycans/G10225UW>;
	glycan:glycosylates gcgs:285_666o118o675o691o673.


### Glycosylation_site
gcgs:285_666o118o675o691o673
	a glycan:Glycosylation_site;
	faldo:location gcl:285_666o118o675o691o673.


### One Of Position
gcl:285_666o118o675o691o673
	a faldo:OneOfPosition;
	faldo:location gclp:285_666;
	faldo:location gclp:285_118;
	faldo:location gclp:285_675;
	faldo:location gclp:285_691;
	faldo:location gclp:285_673.


### Exact Position
gclp:285_666
	a faldo:ExactPosition;
	faldo:position "666"^^xsd:int;
	faldo:reference gcp:285.
gclp:285_118
	a faldo:ExactPosition;
	faldo:position "118"^^xsd:int;
	faldo:reference gcp:285.
gclp:285_675
	a faldo:ExactPosition;
	faldo:position "675"^^xsd:int;
	faldo:reference gcp:285.
gclp:285_691
	a faldo:ExactPosition;
	faldo:position "691"^^xsd:int;
	faldo:reference gcp:285.
gclp:285_673
	a faldo:ExactPosition;
	faldo:position "673"^^xsd:int;
	faldo:reference gcp:285.

### Protein
gcp:285 
	a up:Protein;
	rdfs:label "Inter-Alpha-Trypsin Inhibitor Heavy Chain H2";
	foaf:primaryTopic <http://identifiers.org/uniprot/P19823>;
	rdfs:seeAlso <http://purl.uniprot.org/uniprot/P19823>.
```
- ### WURCS: Web3 Unique Representation of Carbohydrate Structures
  - Testing MolFileToWURCS software with PubChem (Evan, Issaku)
    - we discussed to see what in PubChem can have a computed WURCS2 string to better support Glycomics.
      - (https://github.com/glycoinfo/MolfileToWURCS2.0/issues)

## Day 4

#### Development of referenced glycan graph to encapsulate diseases and references for glycans and glycoproteins

<img src="https://user-images.githubusercontent.com/4487545/30427744-e68dd78c-998b-11e7-800a-1e009ee37b03.JPG" width="420px">


#### SNFG Legend Generator prototype done! [click here](https://rings.glycoinfo.org/snfg_legend_generator/new)
1. Select symbols, options( rows, cols, name format ) 
<img src="https://user-images.githubusercontent.com/18185831/30439675-67af7c12-99af-11e7-9364-c586510e7b91.png" width="500px">

2. Click submit. Legend PPowerPoint file download!
<img src="https://user-images.githubusercontent.com/18185831/30439681-6c9482b8-99af-11e7-88ed-d84e75088f9f.png" width="500px">

#### Immune Epitope Database (IEDB) links to GlyTouCan
  1. mapping IEDB and GlyTouCan done. 
  - 1,908 entries were mapped.

#### Assessment of KEGG Pathways and related metadata to integrate into GlyCosmos

