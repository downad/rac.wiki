Was kann rac - Regions, Areas and City for Minetest 

Verwalten von Regionen.
Alle Regionen können mit Attributen gesteuert werden. Dabei ist die nicht gesetzte Region, die Wildnis auch verwaltbar.
In der Version 1.0 der Attribute gibt es
diese Attribute:
{"owner","region_name","claimable","zone","protected","guests","pvp","mvp","effect",version }
Attribut|Variablen-Typ| Eigenschaft
-----|------|-------
owner|	ein String | wer besitzt diese Region
region_name |  ein String|
claimable| ein Boolean|
zone| ein String |						as string, allowed_zones = { "none", "outback", "city", "plot", "owned"  },
protected| ein Boolean|
guests	| ein String|						as string, comma separated Player_names
pvp	| ein Boolean|								as boolean
mvp	|ein Boolean|								as boolean
effect	| ein String |						as string, allowed_effects = {"none", "hot", "dot", "bot", "choke", "holy", "evil"},
 version|

						as string
		claimable = false, -- true wenn der Player das Gebiet claimen darf
		zone = "none",  
		allowed_zones = { "none","outback", "city", "plot", "owned"  },
		protected = true,	-- der admin stellt das um wenn nötig
		guests = "",		--empty list finals with ','
		pvp = false,
		mvp = true,
		effect = "none",
		allowed_effects = {"none", "hot", "dot", "bot", "choke", "holy", "evil"},
		version = "1.0",