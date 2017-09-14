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
- https://github.com/geneontology/noctua/issues/465 OPEN
- https://github.com/geneontology/noctua/issues/308 PROGRESS, paused
- https://github.com/geneontology/noctua/issues/426 OPEN

### Goals

- [X] Look at best way to get PubMed info
  - Some searching and talking, will go with Wikidata initially
- [X] Get the Noctua CLI client an embedded SPARQL method set for endpoint exploration and prototyping
- [X] Pull data from PubMed into live graph editor interface, using templated queries
  - see open tickets above
- [ ] Further enrich interface / pull other data from other sources (on curator feedback?)
  - see open tickets above

### TODO

- [ ] Talk to Sebastian and Kiyoko
