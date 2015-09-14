**Work in progress**

This is a step-by-step guide on how to customize the [Open PHACTS Docker install](https://github.com/openphacts/ops-platform-setup/tree/master/docker) to add additional data. 

We assume you already have the Open PHACTS API running on [http://localhost:3002/](http://localhost:3002/) (or equivalent), and the Virtuoso Sparql endpoint on [http://localhost:3003/sparql](http://localhost:3003/sparql).

The data to load must already be in a [RDF format](http://www.w3.org/TR/rdf11-primer/), for instance [N-Triples](http://www.w3.org/TR/n-triples/) or [Turtle](http://www.w3.org/TR/turtle/). This page does not detail how to generate RDF from other data sources, various tools and approaches are available. 

As a running example, we will add and integrate the NCATS [Open Phenotypic Drug Screening Resource RDF data](https://spotlite.nih.gov/ncats/opdsr/tree/master/rdf/data) (OPDSR)  with the Open PHACTS 1.5 release.

## Loading RDF

The RDF store of Open PHACTS is [OpenLink Virtuoso](https://github.com/openlink/virtuoso-opensource)
The [Virtuoso docker image](https://hub.docker.com/r/stain/virtuoso/) includes instructions for [staging](https://github.com/stain/virtuoso-docker/blob/master/README.md#staging).

It is possible to perform staging within a running Virtuoso instance (`docker exec -it ops-virtuoso bash`, use `wget` inside `/staging`, start `isql` and run [`ld_dir`](http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VirtBulkRDFLoader) and `rdf_loader_run()`) - but this tutorial uses the simpler approach documented for the Docker image.

The first step is to stop the running virtuoso instance. From the previously installed `ops-platform-setup/docker`, run:

    docker-compose stop virtuoso

The second step is to retrieve the RDF data that is to be loaded to a new, temporary staging directory, let's say `/data/rdf`. You might need to use tools like `scp`, `wget --recursive` or similar. In this example, we are lucky in that the [OPDSR data is available as a git repository](https://spotlite.nih.gov/ncats/opdsr)

    cd /data/rdf
    git clone https://spotlite.nih.gov/ncats/opdsr.git

(Note that this particular checkout will take a fair amount of time)
    
In this particular case the RDF data is located in the subfolder `rdf/data`:
    
    cd opdsr
    ls rdf/data



## Exploring the RDF data

A first step is to get to know the RDF data that is to be loaded, to understand its model and select which types and properties should be integrated into the RDF store.
