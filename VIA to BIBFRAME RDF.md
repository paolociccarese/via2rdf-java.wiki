### Example of VIA record
```
{
    "via:recordId": "HUAM211406",
    "via:work": {
        "via:materials": "Handscroll; ink and gold on silk",
        "via:image": {
            "via:restrictedImage": "false",
            "via:image": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc"
        },
        "via:culture": {
            "via:term": "Japanese"
        },
        "via:dimension": "24.4 cm (9 5/8 in.)",
        "via:workTypes": [
            "calligraphy",
            "handscroll"
        ],
        "via:repository": {
            "via:name": "Harvard Art Museums"
        },
        "via:notes": [
            "Signature: Konoe Motohiro; date: 1688 (colophon)",
            "Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia"
        ],
        "via:style": {
            "via:term": "Edo period, Early, 1615-1704"
        },
        "via:copyright": "? President and Fellows of Harvard College",
        "via:place": {
            "via:term": "Japan"
        },
        "via:thumbnail": {
            "via:url": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc"
        },
        "via:topic": {
            "via:term": "Calligraphy"
        },
        "via:freedate": "Early Edo period, late 17th century",
        "via:creator": {
            "via:nationality": "Japanese",
            "via:dates": "1648-1722",
            "via:nameElement": "Konoe, Motohiro"
        }
    }
}
```
### Transformations

* [1. VIA2BIBFRAME: Identifier](./1.-VIA2BIBFRAME:-Identifier)
* [2. VIA2BIBFRAME: Work](./2.-VIA2BIBFRAME:-Work)
* [3. VIA2BIBFRAME: Place](./3.-VIA2BIBFRAME:-Place)
* [4. VIA2BIBFRAME: Topics](./4.-VIA2BIBFRAME:-Topics)
* [5. VIA2BIBFRAME: Authors](./5.-VIA2BIBFRAME:-Authors)
* [6. VIA2BIBFRAME: Notes](./6.-VIA2BIBFRAME:-Notes)
* [7. VIA2BIBFRAME: Instances](./7.-VIA2BIBFRAME:-Instances)
* [8. VIA2BIBFRAME: Dimensions](./8.-VIA2BIBFRAME:-Dimensions)

### Result in JSON-LD
```
{
    "@id":"http://ld4l.harvard.edu/resources/via/HUAM211406",
    "@type":"bf:Work",
    "bf:place": {
        "@type":"bf:Place",
        "bf:label":"Japan",
        "bf:authorizedAccessPoint":"Japan",
        "bf:hasAuthority": {
             "@type":["madsrdf:Authority","madsrdf:ComplexSubject"],
             "madsrdf:authoritativeLabel":"Japan"
        } 
    },
    "bf:subject": { 
      "@type":"bf:Topic",
      "bf:label":"Armed Services Vocational Aptitude Battery--Study guides",
      "bf:authorizedAccessPoint":"Armed Services Vocational Aptitude Battery--Study guides",
      "bf:hasAuthority": { 
         "@type":["madsrdf:Authority", "madsrdf:ComplexSubject"],
         "madsrdf:authoritativeLabel":"Armed Services Vocational Aptitude Battery--Study guides"
      }
   },
   "bf:creator": { 
      "@type":"bf:Person",
      "bf:label":"Konoe, Motohiro",
      "bf:authorizedAccessPoint":"Konoe, Motohiro",
      "bf:hasAuthority": { 
         "@type":["madsrdf:Authority","madsrdf:authoritativeLabel"],
         "madsrdf:authoritativeLabel":"Konoe, Motohiro"
      }
   },
   "bf:note":["Signature: Konoe Motohiro; date: 1688 (colophon)",
      "Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia"],
   "bf:hasInstance": [
        {
            "@type":["bf:Instance","bf:ThreeDimensionalObject","??:Handscroll"],
            bf:dimensions "24.4 cm (9 5/8 in.)"
        },
        {
            "@type":["bf:Instance","bf:StillImage"],
            ...
        }
    ]
}
```

