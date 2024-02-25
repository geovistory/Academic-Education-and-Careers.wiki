# Connect the persons in the repository with the available information in the BNF


## Find the BNF URIs using the IdRef osl:sameAs properties

<code sparql>
PREFIX n1: <https://ontome.net/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?geovPerson ?geovPersname ?BNFUri ?prefLabel # ?p ?o

WHERE {
  {SELECT *

    {?geovPerson a n1:c21 ;
  				rdfs:label ?geovPersname;
  				n1:p1943 / n1:p1843 ?uri .

            FILTER ( strstarts(?uri,"http://www.idref"))

      BIND (URI(?uri) as ?idRefUri)
  }
  LIMIT 20}

    

          SERVICE <https://data.idref.fr/sparql> {

      ?idRefUri <http://www.w3.org/2002/07/owl#sameAs> ?BNFUri;
           <http://www.w3.org/2004/02/skos/core#prefLabel> ?prefLabel . #;
           #?p ?o.

          }

        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

    }

    LIMIT 1000
</code>