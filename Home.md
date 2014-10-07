The via2rdf-java project is converting the VIA (XML) records into the JSON-DP format which keep track of the provenance of every single bit of information. The JSON-DP format can be enriched with data coming from the Linked Data cloud and eventually translated into Linked Data for Libraries (LD4L) RDF (serialized in JSON-LD).

                    --------------------------     ----------------------
     VIA Record --> | JSON-DP representation | --> | Linked Data Mashup | --> LD4L RDF
        (XML)       |   (with Provenance)    |     |     (JSON-DP)      |       
                    --------------------------     ----------------------

To better understand the data transformation and enrichment [see example](Example-VIA-to-JSON-DP).