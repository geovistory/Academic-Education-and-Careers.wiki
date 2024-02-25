# Connect the persons in the repository with the available information in the BNF


<p/>


## Find the BNF URIs using the IdRef osl:sameAs properties


In this query we limit first to 20 the list of Geovistory persons, then we count how man are linked without restrictions


<code>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;
PREFIX skos: &lt;http://www.w3.org/2004/02/skos/core#&gt;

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
  SERVICE &lt;https://data.idref.fr/sparql&gt; {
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


<code SQL>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;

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
  SERVICE &lt;https://data.idref.fr/sparql&gt; {
      ?idRefUri owl:sameAs ?BNFUri.
          }
        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
    }
}
</code>


### BNF

<code>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;
PREFIX skos: &lt;http://www.w3.org/2004/02/skos/core#&gt;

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
  SERVICE &lt;https://data.idref.fr/sparql&gt; {
      ?idRefUri owl:sameAs ?BNFUri.
OPTIONAL {
    ?idRefUri skos:prefLabel ?prefLabel .
    }
          }
        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

    BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)
  
  OPTIONAL {
  
  SERVICE &lt;https://data.bnf.fr/sparql&gt; {
    ?BNFUri_corr ?p ?o}
  }
   }
   LIMIT 1000
</code>



### BNF count

<code>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;
PREFIX skos: &lt;http://www.w3.org/2004/02/skos/core#&gt;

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
  SERVICE &lt;https://data.idref.fr/sparql&gt; {
      ?idRefUri owl:sameAs ?BNFUri.
OPTIONAL {
    ?idRefUri skos:prefLabel ?prefLabel .
    }
          }
        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))

    BIND(URI(CONCAT((STRBEFORE(STR(?BNFUri), "#foaf:Person")), '#about')) AS ?BNFUri_corr)
  
  OPTIONAL {
  
  SERVICE &lt;https://data.bnf.fr/sparql&gt; {
    ?BNFUri_corr ?p ?o}
  }
   }
GROUP BY ?p
ORDER BY DESC (?eff)
</code>
