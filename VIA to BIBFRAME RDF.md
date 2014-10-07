### Identifiers
Given a namespace prefix such as, for example, http://ld4l.harvard.edu/resources/via/, we can then use the VIA record ID to create a URI, for example http://ld4l.harvard.edu/resources/via/HUAM211406

    "via:recordId" --> PREFIX + Identifier

### Work Types 

    "via:workType" = "Calligraphy" --> bf:genre?

Where [bf:genre](http://bibframe.org/vocab/genre.html)

### Topics

     "via:topic" > "via:term" --> bf:Topic

Where [bf:Topic](http://bibframe.org/vocab/Topic.html).

### Authors

### Notes

    "via:notes" --> bf:note

Where [bf:note](http://bibframe.org/vocab/note.html)

### Repository