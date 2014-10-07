Original **VIA record**:

...

Record in **JSON-DP format**:

	[
		{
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
					"via:dates": "1566-1626",
					"via:nameElement": "Kanze, Tadachika"
				}
			],
			"via:style": [
				{
					"@provenance": {
						"pav:importedFrom": "Via Records"
					},
					"via:term": "Edo period, Early, 1615-1704"
				}
			]
		}
	]

The JSON-DP format tracks the provenance for each piece of information. So if we use the above content as input for a service of Linked Data mashup, some of the content and it's provenance will be updated.