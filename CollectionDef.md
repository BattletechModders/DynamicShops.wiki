Main "workhorse" of config. This block actually define what ItemCollections go to shops. Consists of 2 sections

## Untagged 

List of ItemCollections to add without conditions.

### Example
```
"Untagged" : [
   "itemCollection_minor_Davion"
]
```
`itemCollection_minor_Davion` will be added it this CollectionDef go in work

## Tagged 

List of tag conditions for ItemCollections

### Example
```
"Tagged" : [		
	{
		"Tag" : "planet_industry_research",
		"ItemCollections" : [
			"ItemCollection_SS_Research"
		]
	},
	{
		"Tag" : "planet_industry_manufacturing",
		"ItemCollections" : [
			"ItemCollection_SS_Manufacture"
		]
	}
]
```
if system have "planet_industry_research" - "ItemCollection_SS_Research" will be added. if system have "planet_industry_manufacturing" - "ItemCollection_SS_Manufacture" will be added.
