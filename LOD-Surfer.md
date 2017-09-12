# LOD Surfer at BH17

## What is LOD Surfer
LOD Surfer is a search system to obtain data from LOD based on class-class relationships. Typical usage is:

- 1. A user first inputs a set of instances of a certain class. 
- 2. LOD Surfer suggests classes that are reachable from the input class.
- 3. The user selects output class.
- 4. Then, a set of instances in the output class related the input set of classes.

LOD Surfer find paths of properties from the input class to the output class.

# What we did
## Day 1 (Sep 11)

### Clarifying problems in a search method using SPARQL Builder metadata
- How to process the property "subClassOf"
  - Details: To avoid high order descriptions such as "a class is an instance of another class", subClassOf is sometimes used instead of type. For such datasets, our method can not find any data because our method search "instances".
  - Discussion: Allowing to accept classes 

