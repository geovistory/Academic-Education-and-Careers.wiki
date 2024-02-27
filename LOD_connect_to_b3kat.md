
# Get the bibliographic references in the BibliotheksVerbund Bayern


https://lod.b3kat.de/doc/sparql-endpoint

https://lod.b3kat.de/doc/dokumentation/b3kat-sparql-guide


### Basic query


    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX  rdagr1:<http://rdvocab.info/Elements/>
    PREFIX  dc:<http://purl.org/dc/elements/1.1/>
    PREFIX  dct:<http://purl.org/dc/terms/>

    SELECT DISTINCT ?geovPerson ?geovPersname ?gndUri ?title ?publ_stat 
    WHERE {
        {SELECT *
            {?geovPerson a n1:c21 ;
            rdfs:label ?geovPersname;
            n1:p1943 / n1:p1843 ?uri .
            FILTER ( contains(?uri,"gnd"))
            BIND (URI(?uri) as ?gndUri)
            }
        # LIMIT 50
        }                
        
        SERVICE <https://lod.b3kat.de/sparql> 
            {SELECT DISTINCT ?title ?publ_stat 
            WHERE {
                ?s dct:creator ?gndUri;
                dc:title ?title;
                rdagr1:placeOfPublication ?publ_place;
                rdagr1:publicationStatement ?publ_stat
                } 
            }
        }


# A l'envers 

Mais ne march pas

   PREFIX  rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  rdfs:<http://www.w3.org/2000/01/rdf-schema#>
PREFIX  owl:<http://www.w3.org/2002/07/owl#>
PREFIX  dc:<http://purl.org/dc/elements/1.1/>
PREFIX  dct:<http://purl.org/dc/terms/>
PREFIX  dcmitype:<http://purl.org/dc/dcmitype/>
PREFIX  bibo:<http://purl.org/ontology/bibo/>
PREFIX  frbr:<http://purl.org/vocab/frbr/core#>
PREFIX  event:<http://purl.org/NET/c4dm/event.owl#>
PREFIX  foaf:<http://xmlns.com/foaf/0.1/>
PREFIX  skos:<http://w3.org/2004/02/skos/core#>
PREFIX  geonames:<http://www.geonames.org/ontology#>
PREFIX  marcrel:<http://id.loc.gov/vocabulary/relators/>
PREFIX  rdagr1:<http://rdvocab.info/Elements/>
PREFIX  umbel: <http://umbel.org/umbel#>
PREFIX  b3kat: <http://bsb-muenchen.de/ont/b3katOntology#>
PREFIX n1: <https://ontome.net/ontology/>

SELECT DISTINCT ?geovPerson ?geovPersname ?gndUri ?title ?publ_stat
WHERE {

  
      ?s dct:creator ?gndUri;
       dc:title ?title;
       rdagr1:publicationStatement ?publ_stat.
         
         
  {SERVICE <https://sparql.geovistory.org/api_v1_project_1483135> {

	SELECT ?geovPerson ?geovPersname (URI(?uri) as ?gndUri)
    WHERE   {?geovPerson a n1:c21 ;
            rdfs:label ?geovPersname;
            n1:p1943 / n1:p1843 ?uri .
            FILTER ( contains(?uri,"gnd"))
            }
            
           }
     }
          

}


## Prepare and test
    PREFIX ... [add the prefixes needed!]

    SELECT ?p (count(*) as ?eff)
    WHERE {
        ?s dct:creator <http://d-nb.info/gnd/118561448>;
        ?p ?o.
        } 
    group by ?p
    order by desc(?eff)
    LIMIT 50
    


    SELECT ?o ?p ?o1 
    WHERE {
        ?s dct:creator <http://d-nb.info/gnd/118561448>;
        rdagr1:placeOfPublication ?o.
        OPTIONAL {?o ?p ?o1}.
        } 
LIMIT 50



    SELECT DISTINCT?title ?publ_stat 
    WHERE {
        ?s dct:creator <http://d-nb.info/gnd/118561448>;
        dc:title ?title;
        rdagr1:placeOfPublication ?publ_place;
        rdagr1:publicationStatement ?publ_stat
        } 





### Inverse

    SELECT DISTINCT ?geovPerson ?geovPersname ?gndUri ?title ?publ_stat 
    WHERE {
    
        SERVICE <https://sparql.geovistory.org/api_v1_project_1483135>
        {SELECT *
        WHERE
            {?geovPerson a n1:c21 ;
            rdfs:label ?geovPersname;
            n1:p1943 / n1:p1843 ?uri .
            FILTER ( contains(?uri,"gnd"))
            BIND (URI(?uri) as ?gndUri)
            }
        # LIMIT 50
            }    
        
        
        {SELECT ?title ?publ_stat 
            WHERE {
                ?s dct:creator ?gndUri;
                dc:title ?title;
                rdagr1:placeOfPublication ?publ_place;
                rdagr1:publicationStatement ?publ_stat
                } 
                    }
            
        }



