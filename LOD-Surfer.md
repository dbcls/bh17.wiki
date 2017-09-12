# LOD Surfer at BH17

## What is LOD Surfer
LOD Surfer is a search system to obtain data from LOD based on class-class relationships. Typical usage is:

- A user first inputs a set of instances of a certain class. 
- LOD Surfer suggests classes that are reachable from the input class.
- The user selects output class.
- Then, a set of instances in the output class related the input set of classes.

LOD Surfer find paths from the input class to the output class by traversing class-property-class relations.

# What we did
## Day 1 (Sep 11)

### Clarifying problems in a search method using SPARQL Builder metadata
- How to process the property "subClassOf"
  - Details: To avoid high order description such as "a class is an instance of another class", subClassOf is sometimes used as type. For such datasets, our method can not find any data because our method search "instances".
