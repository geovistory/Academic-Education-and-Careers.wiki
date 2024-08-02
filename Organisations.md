
	


## Properties of organisations (groups)

### List of properties


    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

    SELECT ?p (GROUP_CONCAT(?pLabel; separator=' | ') AS ?pLabelAgg) (SUM(?freqPL) as ?freq)
    WHERE {  
    SELECT ?p ?pLabel (COUNT(*) as ?freqPL)
        WHERE {
            ?s a ontome:c68;
                ?p ?o.
            ?p rdfs:label ?pLabel
        }
        GROUP BY ?p ?pLabel
    }
    GROUP BY ?p
    ORDER BY DESC(?freq)



### Linked organisations

    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

    SELECT ?s ?sLabel ?ext_uri
    WHERE {  
        ?s a ontome:c68;
        owl:sameAs ?ext_uri.
        ?s rdfs:label ?sLabel.
    }