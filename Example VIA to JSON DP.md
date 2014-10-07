Original **VIA record**:

...

Record in **JSON-DP format** (with Provenance):

	[
		{
			"via:work": [
				{
					"via:materials": "Handscroll; ink and gold on silk",
					"via:thumbnail": [
						{
							"via:url": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc",
							"@provenance": {
								"pav:importedFrom": "Via Records"
							}
						}
					],
					"via:place": [
						{
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:term": "Japan"
						}
					],
					"via:image": [
						{
							"via:restrictedImage": "false",
							"via:image": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc",
							"@provenance": {
								"pav:importedFrom": "Via Records"
							}
						}
					],
					"via:topic": [
						{
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:term": "Calligraphy"
						}
					],
					"via:culture": [
						{
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:term": "Japanese"
						}
					],
					"via:dimension": "24.4 cm (9 5/8 in.)",
					"via:repository": [
						{
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:name": "Harvard Art Museums"
						}
					],
					"@provenance": {
						"pav:importedFrom": "Via Records"
					},
					"via:creator": [
						{
							"via:nationality": "Japanese",
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:dates": "1648-1722",
							"via:nameElement": "Konoe, Motohiro"
						}
					],
					"via:freedate": "Early Edo period, late 17th century",
					"via:notes": "Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia",
					"via:style": [
						{
							"@provenance": {
								"pav:importedFrom": "Via Records"
							},
							"via:term": "Edo period, Early, 1615-1704"
						}
					],
					"via:copyright": "? President and Fellows of Harvard College"
				}
			],
			"via:recordId": "HUAM211406",
			"@provenance": {
				"pav:importedFrom": "Via Records"
			}
		}
	]

The JSON-DP format tracks the provenance for each piece of information. So if we use the above content as input for a service of Linked Data mashup, some of the content and it's provenance will be updated.

The same content can be serialized without provenance:

	{
		"via:recordId": "HUAM211406",
		"via:work": {
			"via:materials": "Handscroll; ink and gold on silk",
			"via:dimension": "24.4 cm (9 5/8 in.)",
			"via:freedate": "Early Edo period, late 17th century",
			"via:notes": "Credit Line: Harvard Art Museums/Arthur M. Sackler Museum, Bequest of the Hofer Collection of the Arts of Asia",
			"via:copyright": "? President and Fellows of Harvard College",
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
			"via:thumbnail": {
				"via:url": "http://nrs.harvard.edu/urn-3:HUAM:INV007402_dynmc"
			},
			"via:place": {
				"via:term": "Japan"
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