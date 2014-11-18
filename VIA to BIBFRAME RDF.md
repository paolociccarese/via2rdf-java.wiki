### Example of VIA record
```
{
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
    },
    "via:recordId": "HUAM211406"
}
```

### Identifiers
Given a namespace prefix such as, for example, http://ld4l.harvard.edu/resources/via/, we can then use the VIA record ID to create a URI, for example http://ld4l.harvard.edu/resources/via/HUAM211406

    "via:recordId" --> PREFIX + Identifier

So

    "via:recordId": "HUAM211406" --> http://ld4l.harvard.edu/resources/via/HUAM211406

### Work

    "via:work" --> bf:Work

So

    #Turtle
    http://ld4l.harvard.edu/resources/via/HUAM211406 a bf:Work .

Or

    #JSON-LD
    {
        "@id":"http://ld4l.harvard.edu/resources/via/HUAM211406",
        "@type":"bf:Work"
    }

### Work Types 

    "via:workType" = "Calligraphy" --> bf:genre?

Where [bf:genre](http://bibframe.org/vocab/genre.html), which currently has [Category](http://bibframe.org/vocab/Category.html) as range.

### Place

    "via:place": { --> bf:Place
         "via:term": "Japan"
    },

Where [bf:Place](http://bibframe.org/vocab/Place.html).

    a bf:Place ;
         bf:authorizedAccessPoint "Japan" ;
         bf:hasAuthority [ a madsrdf:Authority,
              madsrdf:ComplexSubject ;
              madsrdf:authoritativeLabel "Japan" ] ;
         bf:label "Japan" 

So

    #Turtle
    http://ld4l.harvard.edu/resources/via/HUAM211406 a bf:Work ;
       bf:place [
          a bf:Place ;
          bf:authorizedAccessPoint "Japan" ;
          bf:hasAuthority [ a madsrdf:Authority,
             madsrdf:ComplexSubject ;
             madsrdf:authoritativeLabel "Japan" ] ;
          bf:label "Japan" ] .

And

    #JSON-LD
    {
        "@id":"http://ld4l.harvard.edu/resources/via/HUAM211406",
        "@type":"bf:Work"
        "bf:place": {
            "@type":"bf:Place",
            "bf:label":"Japan"
            "bf:authorizedAccessPoint":"Japan",
            "bf:hasAuthority": {
                 "@type":["madsrdf:Authority","madsrdf:ComplexSubject"],
                 "madsrdf:authoritativeLabel":"Japan"
            } 
        }
    }

### Topics

     "via:topic" > "via:term" --> bf:Topic

Where [bf:Topic](http://bibframe.org/vocab/Topic.html).

     bf:subject [ a bf:Topic ;
            bf:authorizedAccessPoint "Armed Services Vocational Aptitude Battery--Study guides" ;
            bf:hasAuthority [ a madsrdf:Authority,
                        madsrdf:ComplexSubject ;
                    madsrdf:authoritativeLabel "Armed Services Vocational Aptitude Battery--Study guides" ] ;
            bf:label "Armed Services Vocational Aptitude Battery--Study guides" ];

### Authors

     "via:creator" --> bf:creator

Where [bf:creator](http://bibframe.org/vocab/creator.html).

     bf:creator [ a bf:Person ;
            bf:authorizedAccessPoint "Konoe, Motohiro" ;
            bf:hasAuthority [ a madsrdf:Authority ;
                    madsrdf:authoritativeLabel "Konoe, Motohiro" ] ;
            bf:label "Konoe, Motohiro" ] .


### Notes

    "via:notes" --> bf:note

Where [bf:note](http://bibframe.org/vocab/note.html)

### Repository