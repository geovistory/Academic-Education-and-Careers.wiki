# Connect the persons in the repository with the available information in the BNF


<p/>


## Find the BNF URIs using the IdRef osl:sameAs properties


In this query we limit first to 20 the list of Geovistory persons, then we count how man are linked without restrictions

    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

    SELECT DISTINCT ?geovPerson ?geovPersname ?idRefUri ?prefLabel ?BNFUri 
    WHERE {
      {SELECT *
        {?geovPerson a n1:c21 ;
        rdfs:label ?geovPersname;
        n1:p1943 / n1:p1843 ?uri .
          FILTER ( strstarts(?uri,"http://www.idref"))
          BIND (URI(?uri) as ?idRefUri)
      }
      LIMIT 50}
      SERVICE <https://data.idref.fr/sparql> {
          ?idRefUri owl:sameAs ?BNFUri.
    OPTIONAL {
        ?idRefUri skos:prefLabel ?prefLabel .
        }
              }
            FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
        }
        LIMIT 1000
</code>



### 24 February 2024: 274 persons



    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>

    SELECT (COUNT(*) as ?freq)
    WHERE {
    SELECT DISTINCT ?geovPerson ?idRefUri  ?BNFUri 
    WHERE {
      {SELECT *
        {?geovPerson a n1:c21 ;
        n1:p1943 / n1:p1843 ?uri .
          FILTER ( strstarts(?uri,"http://www.idref"))
          BIND (URI(?uri) as ?idRefUri)
      }
      }
      SERVICE <https://data.idref.fr/sparql> {
          ?idRefUri owl:sameAs ?BNFUri.
              }
            FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
        }
    }




### BNF


    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

    SELECT DISTINCT ?geovPerson ?BNFUri_corr ?p ?o
    WHERE {
      {SELECT *
        {?geovPerson a n1:c21 ;
        rdfs:label ?geovPersname;
        n1:p1943 / n1:p1843 ?uri .
          FILTER ( strstarts(?uri,"http://www.idref"))
          BIND (URI(?uri) as ?idRefUri)
      }
      LIMIT 50}
      SERVICE <https://data.idref.fr/sparql> {
          ?idRefUri owl:sameAs ?BNFUri.
    OPTIONAL {
        ?idRefUri skos:prefLabel ?prefLabel .
        }
              }
            FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

        BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)
      
      OPTIONAL {
      
      SERVICE <https://data.bnf.fr/sparql> {
        ?BNFUri_corr ?p ?o}
      }
      }
      LIMIT 1000




### BNF count outgoing


    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

    SELECT (COUNT(*) as ?eff) ?p
    WHERE {
      {SELECT *
        {?geovPerson a n1:c21 ;
        rdfs:label ?geovPersname;
        n1:p1943 / n1:p1843 ?uri .
          FILTER ( strstarts(?uri,"http://www.idref"))
          BIND (URI(?uri) as ?idRefUri)
      }
      #LIMIT 50
    }
      SERVICE <https://data.idref.fr/sparql> {
          ?idRefUri owl:sameAs ?BNFUri.
    OPTIONAL {
        ?idRefUri skos:prefLabel ?prefLabel .
        }
              }
            FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

        BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)
      
      OPTIONAL {
      
      SERVICE <https://data.bnf.fr/sparql> {
        ?BNFUri_corr ?p ?o}
      }
      }
    GROUP BY ?p
    ORDER BY DESC (?eff)


### BNF count incoming

    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

    SELECT (COUNT(*) as ?eff) ?p
    WHERE {
    {SELECT *
    {?geovPerson a n1:c21 ;
    rdfs:label ?geovPersname;
    n1:p1943 / n1:p1843 ?uri .
    FILTER ( strstarts(?uri,"http://www.idref"))
    BIND (URI(?uri) as ?idRefUri)
    }
    #LIMIT 50
    }
    SERVICE <https://data.idref.fr/sparql> {
    ?idRefUri owl:sameAs ?BNFUri.
    OPTIONAL {
    ?idRefUri skos:prefLabel ?prefLabel .
    }
    }
    FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
    BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)
    OPTIONAL {
    SERVICE <https://data.bnf.fr/sparql> {
    ?s ?p ?BNFUri_corr }
    }
    }
    GROUP BY ?p
    ORDER BY DESC (?eff)



## Publishing places


    PREFIX n1: <https://ontome.net/ontology/>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

    SELECT (COUNT(*) as ?eff) ?p
    WHERE {
    {SELECT *
    {?geovPerson a n1:c21 ;
    rdfs:label ?geovPersname;
    n1:p1943 / n1:p1843 ?uri .
    FILTER ( strstarts(?uri,"http://www.idref"))
    BIND (URI(?uri) as ?idRefUri)
    }
    #LIMIT 50
    }
    SERVICE <https://data.idref.fr/sparql> {
    ?idRefUri owl:sameAs ?BNFUri.
    OPTIONAL {
    ?idRefUri skos:prefLabel ?prefLabel .
    }
    }
    FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

    BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)


    OPTIONAL {

    SERVICE <https://data.bnf.fr/sparql> {
    ?s <http://id.loc.gov/vocabulary/relators/aut> ?BNFUri_corr;
        <http://rdvocab.info/Elements/placeOfPublication> ?placePubl.
    ?placePubl ?p ?o.    }
    }
    }
    GROUP BY ?p
    ORDER BY DESC (?eff)
