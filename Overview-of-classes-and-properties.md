
## Classes and properties

We list classes and properties and their frequency to give a first impression of the contents of this repository.


### List of classes

    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

    SELECT ?class (GROUP_CONCAT(?classLabel; separator=' | ') AS ?classLabelAgg) (SUM(?freqCL) as ?freq)
    WHERE {  
    SELECT ?class ?classLabel (COUNT(*) as ?freqCL)
    WHERE {
        ?s rdf:type ?class.
        ?class rdfs:label ?classLabel.
    }
    GROUP BY ?class ?classLabel
    }
    GROUP BY ?class
    ORDER BY DESC(?freq)


### List of properties


    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

    SELECT ?p (GROUP_CONCAT(?pLabel; separator=' | ') AS ?pLabelAgg) (SUM(?freqPL) as ?freq)
    WHERE {  
    SELECT ?p ?pLabel (COUNT(*) as ?freqPL)
        WHERE {
            ?s ?p ?o.
            ?p rdfs:label ?pLabel
        }
        GROUP BY ?p ?pLabel
    }
    GROUP BY ?p
    ORDER BY DESC(?freq)
                