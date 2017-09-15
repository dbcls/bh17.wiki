# MEO-EnvO Summary

2017-09-15 by Shinya Suzuki

# Urgent need (Note for Mori-san)

* **Upload the ontology file of MEO to** http://purl.jp **so that it can be referenced from the URI**
* Although MEO's classes are referred from EnvO, its URIs are dead link
* Map classes relation with [Google Spread Sheet (only visible for Mori-san, Pier and me)](https://docs.google.com/spreadsheets/d/1UZ4Wk322_Jy3u6f7EEoUyJCMhD1SvY_KXyVKFe8Ojtk/edit#gid=1461191841)

## About the system

### Overall picture

![ENVO-MEO.png](https://lh3.googleusercontent.com/lRyoBgBrbdP5qvpyD_EywbgbrtwbOhgsqT5t278rVJP7wLOSE3jVTsubJ0aclEoJjaaTgMfcbq6u5A=s0)

* Manage word semantics with EnvO
* Words used in MEO are separated from EnvO and exported to
* These exported words are able to restructure as MEO for analysis and research purposes
* At this time, each class of MEO has ID of both MEO and EnvO
* If there are words we want to add, EnvO-team can exports these words from EnvO or other ontologies like FoodOn

### Add words

* We add new words not only to MEO but to EnvO
    * Submitting an issue to github
* Since EnvO focuses on the macro environment mainly, sometimes we have to submit issue to other ontologies for habitat that  is specific to microorganisms
    * Food: [FoodOn](https://github.com/FoodOntology/foodon)
    * Animal part: [UBERON](https://github.com/obophenotype/uberon)
        * [FAO](http://sig.biostr.washington.edu/projects/fm/AboutFM.html) may also be good, but it seems that it is not suitable because there is no upper ontology
    * UBERON and FAO are likely to be merged in the future
    * Plant parts: [PO](https://github.com/Planteome/plant-ontology)
* State classes classified by MEO are handled as quality classes by EnvO

## Specific procedure

### Google SpreadSheet

* Write the URI of the external ontology in uri column
* NA value are inputted for classes not in EnvO
    * If it is in EnvO and the semantics looks same, but the words are different, manually input the corresponding URI
    * If you can find it in an external ontology other than EnvO, please reference to ```Import / Export``` section
    * If you cannot find out it in external ontology, please reference to ```Issue submit``` section

### Import / Export

* For words on other ontologies that you would like EnvO to include, follow the steps below to add it

1. Folk [EnvO](https://github.com/EnvironmentOntology/envo)
2. Open a file like ```foodon_terms.txt``` in```/src/envo/imports /```
    2-1. If there is no corresponding file for the ontology, submit an issue to EnvO and get authorization
3. Enter the URI of the target ontology and its own label in the file
4. Submit PullRequests
5. Make it Merge on EnvO side
6. Pier built EnvO, and corresponding classes are extracted from each ontology and become available through EnvO.
7. You can import new classes to MEO!

### Issue submit

* If you do not have it on other ontologies, submit Issue and have it added
    * This is necessary for guaranteeing the validity of semantics (it makes the paper easier to write)
* Submit the issue in the following format.
    * [NTR: yokan and friends](https://github.com/FoodOntology/foodon/issues/30) : Submitted by Pier
* For each element, the phrase to be described is as follows (the essential one is bold)
    * Issue title: NTR should be attached
    * **label**: Phrase to add
    * **definition**: Definition of words
        * You do not have to think about the definition yourself, you seem to be able to copy from public domain resources like Wikipedia (in the case of Yokan it did)
        * Make it as Generic and accurate as possible
    * xdbref: definition source that looks suitable to be annotated in the ontology
        * Decrease indent by one
    * exact / broad / narrow synonym: synonyms
    * subClassOf: expected superClass

# What Suzuki did during Biohackathon 2017

* I got an explanation about the above system from Pier (I SINCERELY thank you)
* Words of MEO, related to foods, are organized in Spread Sheet
    * Words that does not exist in FoodOn: described as "It is not in FOODON"
    * Words that submitted Issue to FoodOn: "Issued to FoodOn"
    * Words that exist in FoodOn: I made it empty
        * After importing to EnvO, you can use it from MEO
        * They will be mapped to MEO by complete match
* Complete matching words to FoodOn are described in EnvO's ```/src/envo/imports/footon_terms.txt```
* I submitted some of new term requests to FoodOn
    * [NTR: yokan and friends](https://github.com/FoodOntology/foodon/issues/30) : with Pier
    * [NTR: Coconuts related terms](https://github.com/FoodOntology/foodon/issues/31)
    * [NTR: Wine (wide sense) related terms](https://github.com/FoodOntology/foodon/issues/32)
    * [NTR: Cheese related terms](https://github.com/FoodOntology/foodon/issues/34)
    * [NTR: Fermented food product in East Asian region, especially Thailand](https://github.com/FoodOntology/foodon/issues/36)
* I submitted [issue about new word addition](https://github.com/obo-behavior/behavior-ontology/issues/44) to NBO (with Pier)
    * [PR issued, merged](https://github.com/obo-behavior/behavior-ontology/pull/46)

## What is likely to be needed in the foreseeable future

### Organize new data structure

* Not all words in MEO are mapped to EnvO at 1:1
    * In the case of dice pork bacon, it will be told to use ```diced``` and ```pork bacon``` classed in FoodOn
    * In this case, we have to make it possible to access both the sample whose ```pork bacon``` is annotated and the sample both``` diced ``` and ```pork bacon``` are annotated

#### Note: About the semantics of data structures

```
In this case, we organize RDF as follow under the current MicrobeDB.jp schema

SampleA isSampledFrom MEO_XXXXXXX.
SampleA isSampledFrom MEO_YYYYYYY.

But Pier commented that "This is sampling from pork bacon, but it does not sampled from diced." 
It is correct. We have to develop proper data structure.

```

### Building an automatic deploy system to purl.jp

* In order to be able to refer to the ontology file from Web, it would be better to automatically upload the latest version of MEO to purl.jp
* If there is an API on purl.jp operated by NBDC, we can use git, CI system like TravisCI, jenkins or etc...
    * [Help page of purl.jp](http://purl.jp/docs/help.html#domainmodify)