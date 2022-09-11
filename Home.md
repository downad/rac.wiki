Was kann rac - Regions, Areas and City for Minetest 

Verwalten von Regionen.
Alle Regionen können mit Attributen gesteuert werden. Dabei ist die nicht gesetzte Region, die Wildnis auch verwaltbar.
In der Version 1.0 der Attribute gibt es
diese Attribute:
{"owner","region_name","claimable","zone","protected","guests","pvp","mvp","effect",version }
Attribut|Variablen-Typ| Eigenschaft
-----|------|-------
owner|	ein String | Wer besitzt diese Region?
region_name |  ein String| Wie heißt diese Region?
claimable| ein Boolean| Darf ein Spieler dort ein Gebiet Claimen?
zone| ein String | erlaubte Zonen { "none", "outback", "city", "plot", "owned" }. Dient der Verwaltung
protected| ein Boolean|Ist die REgion geschützt? Auf geschützten Gebieten kann man nicht "handeln"!
guests	| ein String| Komma ternnen Spielernamen voneinander ab. Gäste können auf geschützten Gebieten "handeln"!
pvp	| ein Boolean| Ist pvp, der Kampf player versus player erlaubt?
mvp	| ein Boolean| Dürfen Monster den Spieler damagen?
effect	| ein String | erlaubte Effekte {"none", "hot", "dot", "bot", "choke", "holy", "evil"}, Ein Effekt beeinflusst den Player. 
version | ein String | Seit Juni 2022 wird die Version 1.0 verwendet.  

