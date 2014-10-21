Starting from the JSON here, we can split what is BIBFRAME Work and what is BIBFRAME Instance. 

	{
		"via:recordId": "HUAM211406",
		"via:work": {
			"via:materials": "Handscroll; ink and gold on silk",
			"via:freedate": "Early Edo period, late 17th century",
			"via:dimension": "24.4 cm (9 5/8 in.)",
			"via:copyright": "? President and Fellows of Harvard College",
			"via:workTypes": [
				"calligraphy",
				"handscroll"
			],
			"via:notes": [
				"Signature: Konoe Motohiro; date: 1688 (colophon)",
				"Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia"
			],
			"via:image": {
				"via:restrictedImage": "false",
				"via:image": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc"
			},
			"via:culture": {
				"via:term": "Japanese"
			},
			"via:repository": {
				"via:name": "Harvard Art Museums"
			},
			"via:style": {
				"via:term": "Edo period, Early, 1615-1704"
			},
			"via:place": {
				"via:term": "Japan"
			},
			"via:thumbnail": {
				"via:url": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc"
			},
			"via:topic": {
				"via:term": "Calligraphy"
			},
			"via:creator": {
				"via:nationality": "Japanese",
				"via:dates": "1648-1722",
				"via:nameElement": "Konoe, Motohiro"
			}
		}
	}

And here is the attempt of conversion to BIBFRAME

```
    <http://ld4l.harvard.edu/resources/via/HUAM211406> a bf:Manuscript, bf:Work ; 
       bf:creator [ a bf:Person ;
            bf:authorizedAccessPoint "Konoe, Motohiro" ;
            bf:hasAuthority ?resource ;
            bf:label "Konoe, Motohiro" ] . 
       bf:genre [  a bf:Category ;
            bf:authorizedAccessPoint "Handscroll" ;
            bf:categorySource "?" ;
            bf:categoryType "form" ;
            bf:categoryValue "Handscroll" ] . 
       bf:genre [  a bf:Category ;
            bf:authorizedAccessPoint "Ink and gold on silk" ;
            bf:categorySource "?" ;
            bf:categoryType "carrier" ;
            bf:categoryValue "Ink and gold on silk" ] . 
       bf:originPlace [ a bf:Place ;
            bf:authorizedAccessPoint "Japan" ;
            bf:hasAuthority ?resource ;
            bf:label "Japan" ] .
       bf:subject [ a bf:Topic ;
            bf:authorizedAccessPoint "Calligraphy" ;
            bf:hasAuthority [ a madsrdf:Authority,
                    madsrdf:ComplexSubject ;
                    madsrdf:authoritativeLabel "Calligraphy" ] ;
            bf:label "Calligraphy" ];
       bf:note 
         "Signature: Konoe Motohiro; date: 1688 (colophon)",
         "Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia"
       bf:hasInstance [ a bf:Instance ;
            bf:distribution [ a bf:Provider
                 bf:providerName [ a bf:Organization
                      bf:label "Harvard Art Museums" 
                 ] .
            ] ;
            bf:providerStatement "Harvard Art Museums" ;
            bf:dimensions "24.4 cm (9 5/8 in.)" ] .
```
And for the digital image:
```
       <http://ld4l.harvard.edu/resources/via/HUAM211406/2> a bf:Work ;
         bf:derivedFrom <http://ld4l.harvard.edu/resources/via/HUAM211406> ;
         bf:hasInstance [ 
            <http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc> 
                   a bf:Instance, bf:Electronic, xx:Image ;
             bf:distribution [ a bf:Provider
                 bf:providerName [ a bf:Organization
                      bf:label "Harvard University Library" 
                 ] .
            ] ;
            bf:providerStatement "Harvard University Library" ] .
```

http://dbpedia.org/page/Konoe_Motohiro

