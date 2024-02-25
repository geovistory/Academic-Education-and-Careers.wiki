# Connect the persons in the repository with the available information in the BNF


<p/>


## Find the BNF URIs using the IdRef osl:sameAs properties


In this query we limit first to 20 the list of Geovistory persons, then we count how man are linked without restrictions


<code>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;
PREFIX owl: &lt;http://www.w3.org/2004/02/skos/core#&gt;

SELECT DISTINCT ?geovPerson ?geovPersname ?BNFUri ?prefLabel 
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
      ?idRefUri owl:sameAs> ?BNFUri;
           skos:prefLabel> ?prefLabel .
          }
        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
    }
    LIMIT 1000
</code>

444 perons


<code SQL>
PREFIX n1: &lt;https://ontome.net/ontology/&gt;
PREFIX rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt;
PREFIX owl: &lt;http://www.w3.org/2002/07/owl#&gt;
PREFIX owl: &lt;http://www.w3.org/2004/02/skos/core#&gt;

SELECT (COUNT(*) as ?freq)
WHERE {
SELECT DISTINCT ?geovPerson ?geovPersname ?BNFUri ?prefLabel 
WHERE {
  {SELECT *
    {?geovPerson a n1:c21 ;
  	rdfs:label ?geovPersname;
  	n1:p1943 / n1:p1843 ?uri .
      FILTER ( strstarts(?uri,"http://www.idref"))
      BIND (URI(?uri) as ?idRefUri)
  }
  }
  SERVICE &lt;https://data.idref.fr/sparql&gt; {
      ?idRefUri owl:sameAs ?BNFUri;
           <http://www.w3.org/2004/02/skos/core#prefLabel> ?prefLabel .
          }
        FILTER( CONTAINS(STR(?BNFUri), 'bnf'))
    }
}
</code>

