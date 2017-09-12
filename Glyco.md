# Glyco BioHackathon Page

## Day 1

- GlycoEpitope links to GlyTouCan done!
- Discussed GlyComb development integrating GlyTouCan and jPOST
![Overview screenshot](https://www.dropbox.com/s/jjmcl90tomkpu80/IMG_0802.JPG?raw=1)

- Disucussed GlycoSuite RDF development
  - What the relationship each data such as Taxnonomy, Protein, Glycosilation site, Tissue, Structure(glycan) and Disease.
  - How to use D2RQ mapper?

- SNFG Legend Generator
  - create Web Page done
  - creating generator docker image  

- Immune Epitope Database (IEDB) links to GlyuTouCan
  1. download molecular structure (sdfile) from ChEBI ftp-site (ftp://ftp.ebi.ac.uk/pub/databases/chebi/SDF/).
  2. convert to WURCS. 
  - ChEBI SDFile is not standard format, modified atomic symbols (R1, R2, R3, R4, R5, R#).
  - generating WURCS using MolfileToWURCS2.0 (https://github.com/glycoinfo/MolfileToWURCS2.0).

## Day 2