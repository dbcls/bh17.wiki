### Participants

Seth Carbon, Sebastian (interested), Kiyoko (interested)

### Description

The world is full of rich resources for curators that fall outside the core dataset maintained by the Gene Ontology datastores. We’d like to start utilizing external SPARQL endpoints to support the curation process.

This task has innumerable possible sub-tasks, but the core one that we’d like to try as a test bed is pulling in PubMed information (authors, year, abstract) during input, possibly using Wikidata.

### Additional context

#### Software

- Noctua: http://noctua.geneontology.org / https://github.com/geneontology/noctua
- Noctua CLI client: https://github.com/geneontology/noctua-repl

#### Tickets

- https://github.com/geneontology/noctua/issues/494 CLOSED Day 2
- https://github.com/geneontology/noctua/issues/496 CLOSED Day 4
- https://github.com/geneontology/noctua/issues/308 WORKING, BLOCKED by #399
- https://github.com/geneontology/noctua/issues/426 WORKING, BLOCKED by #399
- https://github.com/geneontology/noctua/issues/465 OPEN

### Goals

- [X] Look at best way to get PubMed info
  - Some searching and talking, will go with Wikidata initially
- [X] Get the Noctua CLI client an embedded SPARQL method set for endpoint exploration and prototyping
- [X] Pull data from PubMed into live graph editor interface, using templated queries
  - see #308 and #426 above
- [X] Looking into PMID use and PMID misses with Sebastian
  - for a lot of our papers, they do not seem to be in the Wikidata system yet
  - Sebastian suggested an automatic population API (in slack #general); after initial run, we'll look at scripting that in our pipeline somehow
  - scripts an initial pass, see ticket
- [ ] Look into templated SPARQL query interface for end-users

### TODO

- [X] Talk to Sebastian and Kiyoko

### Afterwards

https://docs.google.com/document/d/1crF_fVt-9ZMnRSGTO9OLt6AmJ86F9zWjtjuxqU8cI7M/edit#heading=h.tqj2yk7k9t5z