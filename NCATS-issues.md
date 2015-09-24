
https://spotlite.nih.gov/ncats/opdsr/  has no documentation or README. Where do I start? The [example queries](https://spotlite.nih.gov/ncats/opdsr/tree/master/rdf/rq) are a good help, though!

_The public documentation page is https://ncats.nih.gov/expertise/preclinical/pd2.  There is also documentation ("OPDDR Knowledge Network (KN)") which I have prepared and will share separately._

There have been several changes since the last tag 20150209 - will there be another tag/release we can refer to, or should we use 20150209? What is the current plan?

_Currently no tag, only the date, but that is a great idea.  I will tag._

No VoID fil for the dataset and its linksets.

See
http://www.openphacts.org/specs/datadesc/
http://voideditor.cs.man.ac.uk/


What is the license of the data?

_I will send the draft VoID file which specifies http://creativecommons.org/licenses/by-sa/3.0/._

Some of the data is a copy of upstream data, e.g. chembl and reactome.

What is the license of the upstream data? I believe that must be included when redistributing those.

What is the version/source of the upstream data? e.g.  do we know which version of chembl is partially included in the NCATS data?

Could upstream data be put in a separate folder so  I can load those from original sources instead?


In particular, chembl_rdf_activity.ttl is a linkset between http://rdf.ncbi.nlm.nih.gov/pubchem/substance/ and http://rdf.ebi.ac.uk/resource/chembl/molecule/ -- great!  But it also includes some chembl data which I don't want to load again. Could this be split?

_These issues are related, and the existing integration with ChEMBL also relevant.  Yes that makes sense to split the ChEMBL RDF from the links into ChEMBL.  I will do that.  Then are the ChEMBL triples needed for OpenPHACTS integration at all?  (They are important regardless for OPDDR as a standalone dataset.)_


npcpd2_substance.ttl contains statements like

```turtle
@prefix ncats_sample: <http://rdf.ncats.nih.gov/ncgc/sample/> .
substance:SID170464775 skos:exactMatch ncats_sample:NCGC00024016-03  .
```

But the server behind http://rdf.ncats.nih.gov/ncgc/sample/NCGC00024016-03 does not exist. Is this ncats_sample: the wrong namespace or is this intentional?

_Intentional.  This is merely a persistent namespace (URIs), not a server (URLs)._

(there is no further data from the ncats_sample identifiers - so I might need some help as to what is the purpose of this link.. is this an internal provenance identifier to the sample?)

_We are probably willing to withhold the ncats_sample links for purposes of integration.  The purpose is simply to associate these compounds with their source and source IDs.  These data are in PubChem in another form._



npcpd2_results.ttl is missing the line:

```turtle
@prefix endpoint: <http://rdf.ncbi.nlm.nih.gov/pubchem/endpoint/> .
```

_Thanks.  Will fix._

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

_Thanks.  Note that Reactome data not to be included this release.  Perhaps it should be removed from the repo for clarity._

## Unknown/confusing properties/classes

I struggled to find out the meaning of these properties, which don't have useful URIs, gives 404 or the result of the URI don't describe the property.

_See forthcoming documentation sheet "OPDDR Knowledge Network (KN), Beta v2
" which has some answers.  Note again, we rely on PubChem for most of these, so reference their docs and semantics._

* http://purl.obolibrary.org/obo/BFO_0000056
* http://www.bioassayontology.org/bao#BAO_0000209
* http://www.bioassayontology.org/bao#BAO_0000210

Or these classes:

* http://www.bioassayontology.org/bao#BAO_0000010
* http://www.bioassayontology.org/bao#BAO_0000015
* http://www.bioassayontology.org/bao#BAO_0000041
* http://www.bioassayontology.org/bao#BAO_0000219
* http://www.bioassayontology.org/bao#BAO_0000223
* http://www.bioassayontology.org/bao#BAO_0002100
* http://www.bioassayontology.org/bao#BAO_0002786
* http://www.bioassayontology.org/bao#BAO_0002805
* http://www.bioassayontology.org/bao#BAO_0002989


These I found labels for: 

* http://purl.obolibrary.org/obo/IAO_0000115 - definition~textual definition
* http://purl.obolibrary.org/obo/IAO_0000118 - alternative term
* http://purl.obolibrary.org/obo/IAO_0000136 - is about
* http://semanticscience.org/resource/CHEMINF_000477 - has PubChem normalized counterpart



## Which classes in which graphs?

```sparql
SELECT ?g ?class ?count WHERE {
  { SELECT ?g ?class (COUNT(?s) AS ?count) WHERE {
       GRAPH ?g {
         ?s a ?class. 
        }
    }
    GROUP BY ?g ?class
  }
  FILTER (?count > 1)
}

ORDER BY ?g DESC(?count)
```

g        | class        | count 
-------- | ------------- | -----
http://example.com/bao_vocabulary_assay.owl 	 | http://www.w3.org/2002/07/owl#Class 	 | 195
http://example.com/chembl_cco.ttl 	| http://www.w3.org/2002/07/owl#Class 	 | 136
http://example.com/chembl_cco.ttl 	| http://www.w3.org/2002/07/owl#DatatypeProperty 	| 45
http://example.com/chembl_cco.ttl 	| http://www.w3.org/2002/07/owl#ObjectProperty 	| 37
http://example.com/chembl_rdf_activity.ttl 	| http://rdf.ebi.ac.uk/terms/chembl#UniprotRef 	| 2653
http://example.com/chembl_rdf_activity.ttl 	| http://rdf.ebi.ac.uk/terms/chembl#SingleProtein 	| 1925
http://example.com/chembl_target.ttl 	| http://rdf.ebi.ac.uk/terms/chembl#SingleProtein 	| 1925
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0000010 	| 30
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0000219 	| 30
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0002805 	| 12
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0002100 	| 6
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0000041 	| 5
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0000223 	| 5
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0002786 	| 5
http://example.com/npcpd2_bao.ttl 	| http://www.bioassayontology.org/bao#BAO_0002989 	| 5
http://example.com/pubchem_pd2_assay.ttl 	| http://www.bioassayontology.org/bao#BAO_0000015 	| 35
http://example.com/pubchem_pd2_substance.ttl 	| http://www.w3.org/2002/07/owl#Class 	| 15
http://example.com/pubchem_pd2_substance.ttl 	| http://www.w3.org/2002/07/owl#ObjectProperty 	| 6
http://example.com/pubchem_pd2_substance.ttl 	| http://purl.obolibrary.org/obo/CHEBI_16813 	| 2
http://example.com/pubchem_pd2_substance.ttl 	| http://purl.obolibrary.org/obo/CHEBI_31719 	| 2
http://example.com/pubchem_pd2_substance.ttl 	| http://purl.obolibrary.org/obo/CHEBI_43968 	| 2
http://example.com/pubchem_pd2_substance.ttl 	| http://purl.obolibrary.org/obo/CHEBI_50567 	| 2
http://example.com/pubchem_pd2_substance.ttl 	| http://purl.obolibrary.org/obo/CHEBI_6746 	| 2
http://example.com/reactome.ttl 	| http://www.biopax.org/release/biopax-level3.owl#Pathway 	| 1743
```


## Which properties in which graph?

```sparql
SELECT ?g ?property ?count WHERE {
  { SELECT ?g ?property (COUNT(?s) AS ?count) WHERE {
       GRAPH ?g {
         ?s ?property ?o. 
        }
    }
    GROUP BY ?g ?property
  }
  FILTER (?count > 1)
}

ORDER BY ?g DESC(?count)
```

g   | property   | count 
--------------  | --------------  | --------------
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 199
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/2000/01/rdf-schema#subClassOf   | 198
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/2000/01/rdf-schema#label   | 194
http://example.com/bao_vocabulary_assay.owl   | http://purl.obolibrary.org/obo/IAO_0000115   | 114
http://example.com/bao_vocabulary_assay.owl   | http://purl.obolibrary.org/obo/IAO_0000118   | 16
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/2000/01/rdf-schema#comment   | 11
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#first   | 5
http://example.com/bao_vocabulary_assay.owl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#rest   | 5
http://example.com/chembl_cco.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 219
http://example.com/chembl_cco.ttl   | http://www.w3.org/2000/01/rdf-schema#label   | 204
http://example.com/chembl_cco.ttl   | http://www.w3.org/2004/02/skos/core#prefLabel   | 203
http://example.com/chembl_cco.ttl   | http://www.w3.org/2000/01/rdf-schema#subClassOf   | 121
http://example.com/chembl_cco.ttl   | http://purl.org/dc/elements/1.1/description   | 120
http://example.com/chembl_cco.ttl   | http://www.w3.org/2000/01/rdf-schema#domain   | 84
http://example.com/chembl_cco.ttl   | http://www.w3.org/2000/01/rdf-schema#range   | 70
http://example.com/chembl_cco.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#first   | 54
http://example.com/chembl_cco.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#rest   | 54
http://example.com/chembl_cco.ttl   | http://www.w3.org/2002/07/owl#unionOf   | 14
http://example.com/chembl_cco.ttl   | http://www.w3.org/2000/01/rdf-schema#subPropertyOf   | 5
http://example.com/chembl_cco.ttl   | http://www.w3.org/2002/07/owl#imports   | 5
http://example.com/chembl_rdf_activity.ttl   | http://rdf.ebi.ac.uk/terms/chembl#hasActivity   | 304248
http://example.com/chembl_rdf_activity.ttl   | http://rdf.ebi.ac.uk/terms/chembl#hasAssay   | 24264
http://example.com/chembl_rdf_activity.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 4578
http://example.com/chembl_rdf_activity.ttl   | http://rdf.ebi.ac.uk/terms/chembl#hasTargetComponent   | 3234
http://example.com/chembl_rdf_activity.ttl   | http://rdf.ebi.ac.uk/terms/chembl#targetCmptXref   | 2653
http://example.com/chembl_rdf_activity.ttl   | http://www.w3.org/2004/02/skos/core#exactMatch   | 2506
http://example.com/chembl_rdf_activity.ttl   | http://purl.org/dc/terms/title   | 1925
http://example.com/chembl_target.ttl   | http://purl.org/dc/terms/title   | 1925
http://example.com/chembl_target.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 1925
http://example.com/npcpd2_assay.ttl   | http://www.bioassayontology.org/bao#BAO_0000209   | 35
http://example.com/npcpd2_assay.ttl   | http://www.w3.org/2000/01/rdf-schema#label   | 35
http://example.com/npcpd2_assay.ttl   | http://www.w3.org/2004/02/skos/core#exactMatch   | 35
http://example.com/npcpd2_bao.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 98
http://example.com/npcpd2_results.ttl   | http://rdf.ncbi.nlm.nih.gov/pubchem/vocabulary#PubChemAssayOutcome   | 26986
http://example.com/npcpd2_results.ttl   | http://purl.obolibrary.org/obo/BFO_0000056   | 24278
http://example.com/npcpd2_substance.ttl   | http://www.w3.org/2004/02/skos/core#exactMatch   | 2510
http://example.com/pubchem_pd2_assay.ttl   | http://purl.org/dc/terms/source   | 35
http://example.com/pubchem_pd2_assay.ttl   | http://purl.org/dc/terms/title   | 35
http://example.com/pubchem_pd2_assay.ttl   | http://www.bioassayontology.org/bao#BAO_0000209   | 35
http://example.com/pubchem_pd2_assay.ttl   | http://www.bioassayontology.org/bao#BAO_0000210   | 35
http://example.com/pubchem_pd2_assay.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 35
http://example.com/pubchem_pd2_substance.ttl   | http://purl.obolibrary.org/obo/BFO_0000056   | 100729
http://example.com/pubchem_pd2_substance.ttl   | http://purl.obolibrary.org/obo/IAO_0000136   | 100729
http://example.com/pubchem_pd2_substance.ttl   | http://semanticscience.org/resource/has-attribute   | 15908
http://example.com/pubchem_pd2_substance.ttl   | http://purl.org/dc/terms/available   | 2510
http://example.com/pubchem_pd2_substance.ttl   | http://purl.org/dc/terms/modified   | 2510
http://example.com/pubchem_pd2_substance.ttl   | http://purl.org/dc/terms/source   | 2510
http://example.com/pubchem_pd2_substance.ttl   | http://semanticscience.org/resource/CHEMINF_000477   | 2506
http://example.com/pubchem_pd2_substance.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 1186
http://example.com/pubchem_pd2_substance.ttl   | http://www.w3.org/2000/01/rdf-schema#comment   | 17
http://example.com/pubchem_pd2_substance.ttl   | http://www.w3.org/2000/01/rdf-schema#label   | 7
http://example.com/pubchem_pd2_substance.ttl   | http://www.w3.org/2002/07/owl#imports   | 5
http://example.com/reactome.ttl   | http://www.w3.org/2000/01/rdf-schema#linkedTo   | 27561
http://example.com/reactome.ttl   | http://www.w3.org/2000/01/rdf-schema#subClassOf   | 1815
http://example.com/reactome.ttl   | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | 1743