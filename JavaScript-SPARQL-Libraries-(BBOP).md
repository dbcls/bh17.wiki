### Participants

Seth Carbon

### Description

The purpose of this project is to get the main Noctua curation tool communicating with the wider world using SPARQL, using JS libraries; the JS library set that we will use (with “namespace” BBOP) are a client/server safe abstraction that has many implementation engines for both sync and async communication, across jQuery (browser), Node.js, Rhino, and Spidermonkey (a style used in many of the BBOP libs: https://github.com/berkeleybop/bbop-rest-manager and https://github.com/berkeleybop/bbop-rest-response ).

### Additional context

N/A

### Goals

- [X] repair and update bbop-rest-manager to support requirements of SPARQL endpoint interaction
  - https supports in nodejs
  - fix issues with GET/POST in some implementations
  - add fine-grained header controls to most implementations
  - tests, tests, tests
  - new release: https://www.npmjs.com/package/bbop-rest-manager of https://github.com/berkeleybop/bbop-rest-manager
- [X] create and release bbop-manager SPARQL endpoint library (bbop-manager-sparql)
  - all work and granular information on this package at https://www.npmjs.com/package/bbop-manager-sparql and from https://github.com/berkeleybop/bbop-manager-sparql
- [X] <strike>create and release bbop-response library (bbop-response-sparql)</strike>
  - decided it was not necessary at this point, considering the current simplicity of what we need; we'll just use the basic JSON returns and https://github.com/berkeleybop/bbop-rest-response
- [X] get familiar with the lay of SPARQL in JavaScript, and SPARQL in general
  - various tutorials, searches, and asks
- [X] SPARQL template usage
  - working on informal template spec for use in Noctua and GO
    - Examples: https://github.com/berkeleybop/bbop-manager-sparql/tree/master/examples
  - examples released in package
- [X] Touch bases with Hirokazu Chiba (of SPANG) about SPARQL templates
  - Summary at: https://github.com/geneontology/go-graphstore/issues/9#issuecomment-329679387

### Afterwards

https://docs.google.com/document/d/1crF_fVt-9ZMnRSGTO9OLt6AmJ86F9zWjtjuxqU8cI7M/edit#heading=h.r95oew3je8m4