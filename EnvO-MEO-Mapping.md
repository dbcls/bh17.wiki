2017-09-15 by Shinya Suzuki

# Urgent need (Note for Mori-san)

* **Upload the ontology file of MEO to** http://purl.jp **so that it can be referenced from the URI**
    * Although MEO's classes are referred from EnvO, its URIs are dead link
* Map classes relation with [Google Spread Sheet (only visible for Mori-san, Pier and me for now)](https://docs.google.com/spreadsheets/d/1UZ4Wk322_Jy3u6f7EEoUyJCMhD1SvY_KXyVKFe8Ojtk/edit#gid=1461191841)

# About the system

## Overall picture

![ENVO-MEO.png](https://lh3.googleusercontent.com/lRyoBgBrbdP5qvpyD_EywbgbrtwbOhgsqT5t278rVJP7wLOSE3jVTsubJ0aclEoJjaaTgMfcbq6u5A=s0)

* Manage the strict semantics and cross-linking with other ontologies with EnvO
* EnvO will maintain a subset for MEO, sharing governance / co-developing with the MEO team
* MEO will import and restructure this subset, relaxing the strict semantics to better suit the analytical objectives in MicrobeDB.jp. It will maintain EnvO URIs on the terms, to allow it to remain linked to the domain ontology and all other resources that link to it. 
* At this time, each class of MEO has ID/URI of both MEO and EnvO
* If there are classes we want to add, EnvO-team/MEO-EnvO-team can create these classes in EnvO or import them from other ontologies like FoodOn.

## Adding classes

* We add new words not only to MEO but to EnvO
    * Submitting an issue to github
* Some of the classes we need will be available in other domain ontologies so we will submit issues to their trackers and import their content into the envoMeo subset. For example:
    * Food: [FoodOn](https://github.com/FoodOntology/foodon)
    * Animal parts: [UBERON](https://github.com/obophenotype/uberon)
    * Fungal parts: [FAO](http://sig.biostr.washington.edu/projects/fm/AboutFM.html) may also be good, but it lacks alignment to an upper ontology
    * Plant parts: [PO](https://github.com/Planteome/plant-ontology)
* State classes classified by MEO are likely to be handled as quality (or maybe disposition) classes by OBO ontologies

## Specific procedure

### Google SpreadSheet

* Relative to MEO, write the URI of the external ontology in uri column
* NA value are inputted for classes not in EnvO
    * If it is in EnvO and the semantics looks same, but the labels are different, manually input the corresponding URI or simply import the term
    * If you can find it in an external ontology other than EnvO, please reference to ```Import / Export``` section
    * If you cannot find out it in external ontology, please reference to ```Issue submit``` section

### Import / Export

During this process, ENVO will concern itself with maintaining stricter semantics than MEO, and interlinking with other ontologies. This may take some time. Thus, temporary classes in MEO may be created (and later merged with requested ENVO classes, when they are created).

* For classes in other ontologies that you would like EnvO to include, follow the steps below to add it

1. Fork [EnvO](https://github.com/EnvironmentOntology/envo)
2. Open a the files that drive the import routines, like ```foodon_terms.txt``` in```/src/envo/imports/```

    2-1. If there is no corresponding file for the ontology, either submit an issue to EnvO to add it, or fork/submit a PR with the changes to the makefile and catalogue.
3. In the respective terms.txt file, enter the URI of the target class and its own label as a comment
4. Submit PullRequests
5. Await review and it merge on EnvO side.
6. Either wait for next EnvO release or, if classes are needed urgently, request an pre-release.
7. You can import new classes to MEO!

### Issue submit

* If you do not have a class that is in the domain of other ontologies, submit an Issue to those ontologies and have it added
    * This is more likely to produce valid of semantics as the domain ontologists can work with it (it makes the paper easier to write)
* Submit the issue in the following format.
    * [NTR: yokan and friends](https://github.com/FoodOntology/foodon/issues/30) : Submitted by Pier
* For each element, the phrase to be described is as follows (the essential one is bold)
    * Issue title: NTR should be attached
    * **label**: Phrase to add
    * **definition**: Textual definition in the genus differentia form (An A is a B which Cs)
        * You do not have to think too deeply about the definition yourself, as the ontology developers will assist. Most of the time, a definition from public domain resources like Wikipedia (in the case of Yokan it did) or textbook definitions would be enough to start the issue.
        * Make it as Generic and accurate as possible
    * dbxref: definition source that looks suitable to be annotated in the ontology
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

# What is likely to be needed in the foreseeable future

## Organize new data structure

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

## Building an automatic deploy system to purl.jp

* In order to be able to refer to the ontology file from Web, it would be better to automatically upload the latest version of MEO to purl.jp
* If there is an API on purl.jp operated by NBDC, we can use git, CI system like TravisCI, jenkins or etc...
    * [Help page of purl.jp](http://purl.jp/docs/help.html#domainmodify)