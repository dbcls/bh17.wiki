__FAIR Projection requires 8 pieces of information:__

1)  The location of the data record
2)  The format of that record
3)  The Subject URI structure
4)  The Subject rdf:type
5)  The predicate of the triple that will be projected
6)  The location of the Object data in the record (e.g., the column in the spreadsheet)
7)  The Object URI structure
8)  The Object rdf:type

With this data, it should be possible to automatically generate FAIR Projector code for that data, generate the RML model for that Projector, and generate the DCAT Distribution block to submit to the Linked Data Platform server that hosts the (a) FAIR Accessor for that data (and submit the Distribution automatically if the LDP Server is known - e.g. the public FAIR Data Point.

[[Reference Implementation|https://peerj.com/articles/cs-110/]]

=============
Sept 13, 2017
=============

Today we created a very ugly, but functional, web interface for this project.  You tell it the URL of your CSV file (e.g. in Zenodo), it displays the first few lines, and asks you which columns you want to convert to Triples.  It then provides you with three Ontology Lookup Service widgets (EBI) that you use to select the subject-type, predicate, and object-type for your triples.  When you click "submit", it creates a FAIR Accessor, an RML Model for your data, a FAIR Projector configuration file (using Plack), and gives you the URL to call to get the data as RDF.

CSV to triples in about 1 minute :-)

