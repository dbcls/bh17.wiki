# What to do with LOD vectors?

## Background

Based on last year's work, see https://github.com/bio-ontology-research-group/walking-rdf-and-owl

## Why?

Our aim was to explore some of the applications that vector-based representations of nodes in Linked Data graphs might enable. We focus on visualization of dataset characteristics and similarity-based search.

## Visualization

We use the t-SNE method to project a set of vectors into 2D space so that they can be plotted. If labels are provided for the nodes (and their corresponding vectors), the labels can also be visualized through node colors.