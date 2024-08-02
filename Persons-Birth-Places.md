

## Getting all birth places of a selected popoulation


    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX ontome: <https://ontome.net/ontology/>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

    SELECT ?label ?long ?lat (count(?sv) * 0.5 as ?radius) (count(?sv) as ?number) ("Birth place" as ?type) ?link
    WHERE {

        # Geographical Place -had presence-> Presence -was at-> Place (lat/long)
        ?s ontome:p147i/ontome:p148 ?place.

        # Geographical Place -label-> label
        ?s rdfs:label ?label.

        # Geographical Place -is place of-> Birth
        ?s ontome:p7i ?sv.
    
        ?sv ontome:p86 ?person.
    
        ?person ontome:p1440 <http://geovistory.org/resource/i13669562>.
    
        # Alternative using property paths
        # ?sv ontome:p86 / ontome:p1440 <http://geovistory.org/resource/i13669562>.

        # Extract lat and long from WKT
        bind(replace(str(?place), '<http://www.opengis.net/def/crs/EPSG/0/4326>', "", "i") as ?rep)
        bind(xsd:float(replace(str(?rep), "^[^0-9\\.-]*([-]?[0-9\\.]+) .*$", "$1" )) as ?long )
        bind(xsd:float(replace( str(?rep), "^.* ([-]?[0-9\\.]+)[^0-9\\.]*$", "$1" )) as ?lat )

        # Append the project query param to the URI
        bind(concat(str(?s), "?p=1483135") as ?link )
    }
    GROUP BY ?label ?long ?lat ?type ?link