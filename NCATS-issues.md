
https://spotlite.nih.gov/ncats/opdsr/  has no documentation or README. Where do I start? The [example queries](https://spotlite.nih.gov/ncats/opdsr/tree/master/rdf/rq) are a good help, though!

There have been several changes since the last tag 20150209 - will there be another tag/release we can refer to, or should we use 20150209? What is the current plan?



No VoID fil for the dataset and its linksets.

See
http://www.openphacts.org/specs/datadesc/
http://voideditor.cs.man.ac.uk/


What is the license of the data?


Some of the data is a copy of upstream data, e.g. chembl and reactome.

What is the license of the upstream data? I believe that must be included when redistributing those.

What is the version/source of the upstream data? e.g.  do we know which version of chembl is partially included in the NCATS data?

Could upstream data be put in a separate folder so  I can load those from original sources instead?


In particular, chembl_rdf_activity.ttl is a linkset between http://rdf.ncbi.nlm.nih.gov/pubchem/substance/ and http://rdf.ebi.ac.uk/resource/chembl/molecule/ -- great!  But it also includes some chembl data which I don't want to load again. Could this be split?



npcpd2_substance.ttl contains statements like

```turtle
@prefix ncats_sample: <http://rdf.ncats.nih.gov/ncgc/sample/> .
substance:SID170464775 skos:exactMatch ncats_sample:NCGC00024016-03  .
```

But the server behind http://rdf.ncats.nih.gov/ncgc/sample/NCGC00024016-03 does not exist. Is this ncats_sample: the wrong namespace or is this intentional?

(there is no further data from the ncats_sample identifiers - so I might need some help as to what is the purpose of this link.. is this an internal provenance identifier to the sample?)





npcpd2_results.ttl is missing the line:

```turtle
@prefix endpoint: <http://rdf.ncbi.nlm.nih.gov/pubchem/endpoint/> .
```


reactome.ttl is missing the . at the end of each @prefix declaration, e.g.

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix biopax3: <http://www.biopax.org/release/biopax-level3.owl#> .
@prefix reactome: <http://identifiers.org/reactome/> .
@prefix uniprot: <http://purl.uniprot.org/uniprot/> .
```
