**Work in progress**

This is a step-by-step guide on how to customize the [Open PHACTS Docker install](https://github.com/openphacts/ops-platform-setup/tree/master/docker) to add additional data. 

We assume you already have the Open PHACTS API running on http://localhost:3002/ (or equivalent), and the Virtuoso Sparql endpoint on http://localhost:3003/sparql .

The data to load must already be in a [RDF format](http://www.w3.org/TR/rdf11-primer/), for instance [N-Triples](http://www.w3.org/TR/n-triples/) or [Turtle](http://www.w3.org/TR/turtle/). This page does not detail how to generate RDF from other data sources, various tools and approaches are available. 

As a running example, we will add and integrate the [NCATS RDF data](https://spotlite.nih.gov/ncats/opdsr/tree/master/rdf/data) with the Open PHACTS 1.5 release.


