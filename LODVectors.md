# What to do with LOD vectors?

### Participants
* Toshiaki Katayama (D3SPARQL, lod4ml, UI)
* Shuichi Kawashima (lod4ml)
* Jerven Bollemann (UniProt querying)
* Michel Dumontier (SMART API, Elasticsearch index/vector search)
* Robert Hoehndorf (backend)

## Background

At last year's Hackathon, a group of biohackers started to build https://github.com/bio-ontology-research-group/walking-rdf-and-owl to generate vector representations for nodes (and properties) in RDF/OWL knowledge graphs. These vectors represent nodes and their context, and can be used in machine learning models for edge prediction and other applications. However, in the Linked Open Data cloud, there are many more potential applications for such vectors. For example, they may allow us to expand query results by including not only the nodes that directly match a (SPARQL) query, but also nodes that are similar (within a certain threshold) to the query results. We may also use dimensionality reduction techniques to project result sets on a 2D space and use this to visualize a set of nodes.

Our aim was to explore some of the novel applications that vector-based representations of nodes in Linked Data graphs might enable. We focus on visualization of dataset characteristics and similarity-based search.

## Methods

### Visualization

We use the t-SNE method to project a set of vectors into 2D space so that they can be plotted. If labels are provided for the nodes (and their corresponding vectors), the labels can be visualized through node colors.

For visualization, we use the [D3SPARQL](http://biohackathon.org/d3sparql/) Scatterplot package.

### Similarity

Similarity is computed using [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) between vectors.

### Indexing and computation of similarity

We hold vectors in an Elasticsearch instance with the [Elastic Vector Scoring](https://github.com/MLnick/elasticsearch-vector-scoring) plugin. Cosine similarity and retrieval of most similar vectors is performed through an Elasticsearch query.

### Generation of meta-data

Michel: please add 

### Implementation and availability

Most code implemented in Groovy and available at https://github.com/bio-ontology-research-group/lodvectors under 2-clause BSD license.

## Results

### Visualization of SPARQL query results: visual classification of proteins

### Similarity-based search

### A FAIR and SMART API

## Discussion