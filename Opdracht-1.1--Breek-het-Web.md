## Localstorage

## Wat is localstorage?
Localstorage is een Javascript object waarin je data kunt opslaan die eigenlijk oneindig beschikbaar blijft op enkele uitzonderingen na. De gebruiker zou het een soort van handmatig kunnen verwijderen in de devtools (niet dat een doorsnee gebruiker dat zou doen). Een gebruiker zou ook de cache en session storage kunnen clearen waardoor de localstorage ook automatisch opgeschoond wordt.

## Omgang met localstorage
De manier waarop velen waaronder wij in de minor localstorage inzetten is niet helemaal waarvoor het eigenlijk bedoelt is. We vinden het heerlijk, het idee dat we er allerlei data in kunnen stoppen wat vervolgens goed toegankelijk is.
Maar het is door een bepaalde reden in het leven geroepen en zonder een goed begrip van localstorage ( en eigenlijk met zoveel dingen op het web ) kan dit al snel foutief worden ingezet. En ik denk dat we daar ook "kritisch" naar moeten blijven kijken.

## Tools

## Tijd voor een test
Wat gebeurt er als ik webstorage compleet uitschakel bij een aantal websites? Hoe verandert dat mijn gebruikerservaring?

Ik heb geprobeerd om bij 9292 te kijken wat voor data zij verzamelen in de localstorage en hoe zich dat verhoudt tot session storage en cookie storage. Wat mij opviel is dat zij heel weinig met localstorage doen. Zij slaan bijv. de informatie op over geaccepteerde cookies en de configuratie van de cookies (bijv. alleen functioneel of dergelijke).

## Kleur uitzetten & kleurenblindheid instellen

## Tools
Voor deze feature heb ik gekeken naar de Colourblinding Chrome extension.

## Test 
### Tesla.com
Bij Tesla, ja, je kunt niet meer zien wat voor kleur auto het is. Maar ik heb de kleuren bekeken door verschillende filters en uiteindelijk zonder kleur en ik moet zeggen dat het qua content nog best wel een oké contrast heeft. Verder heb ik geprobeerd om de website in checkmycolours.com te gooien, maar ik denk dat tesla dat niet zo tof vindt, er een andere bug is of dat het gewoon lang duurt maar ik heb de resultaten helaas nooit kunnen achterhalen.

### 9292
9292 had een verrassende feature die ik niet eerder had gezien. Zij hebben namelijk bovenaan de pagina een knop die de contrast van alle elementen op de website vergroot. 
