Schrijf een Readme met:
een beschrijving van alle features die je hebt getest

## Vooraf
Ik heb mijn PWA project onder de loep genomen omdat WAFS natuurlijk totaal client-side draait, dus daar gaan we al de mist in. En het Oba prototype wat ik samen met Ramon en Lennart heb gemaakt, draait nog niet in een web-omgeving omdat we bezig zijn geweest met de voice assistent.

## Features
### 
### Kleuren
Qua contrast waren er geen errors als ik de site testte met [https://www.checkmycolours.com/](https://www.checkmycolours.com/) 

![Screenshot van contrast / kleur test](https://github.com/TomasS666/browser-technologies-1920/blob/master/images/checkmycolours-PWA.png)

### Javascript uitzetten
De core functionaliteit werkt zonder javascript. Ik ben begonnen met zoveel mogelijk server side te regelen. Tot op het punt dat ik binnenkort pre-rendered statische html ga serveren aan de gebruiker. Dus ik moet heel eerlijk zeggen dat er nog weinig client-side Javascript is. Alleen een progressive enhancement die ervoor zorgt dat als gebruikers een trage netwerkverbinding hebben en het lang duurt voor de afbeeldingen in worden geladen, er toch een soort loading skeleton aanwezig is die laat zien dat er wat aan zit te komen. Met Javascript haal ik die loading state er weer af als het document klaar is met laden.

### Localstorage uitzetten
Localstorage gebruik ik nog niet. Later mogelijk om iets van cookie instellingen van de gebruiker op te slaan. Ik heb er net onderzoek naar gedaan voor dit vak en het is helemaal niet zo handig om daar bijvoorbeeld favoriete films in te willen proppen. Dit kan ook met cookies, sessions of het daadwerkelijk opslaan in een database.

### Custom Fonts
Custom fonts gebruik ik niet en die ben ik ook niet van plan te gaan gebruiken.

### Geen muis
Navigatie zonder muis gaat bij de meeste browsers best goed, op een paar na. Want bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook. Helaas heb ik hier gewoon geen invloed op. Iemand anders had hetzelfde en we hebben nog geen oplossing omdat het echt in de browser lijkt te zitten.

### Beschrijving van de Devices en browsers waarop ik heb getest

### Browsers
### IE11
#### Iets over CSS
IE11 vindt CSS grid natuurlijk niet leuk. Dus daar zal ik iets voor moeten verzinnen. Gelukkig werkt de core wel, alleen is de layout een chaos geworden. Hier zal ik iets van fallbacks kunnen gebruiken of toch flexbox voor nu..

Een groter probleem wat ik vorig jaar ook had en wat erg vervelend is: IE11 ondersteund geen custom CSS properties. Daarom werkt mijn mooie achtergrondkleur niet op de detailpagina en daardoor is de tekst niet te lezen omdat die wel wit is. Dus dan heb je toch een preprocessor nodig als je bijv. variabelen in je CSS zou willen gebruiken of je moet het doen met fallbacks. Maar dan voelt het bijna alsof het nut van een custom property een beetje wegvalt. Ik denk dat het dan ook een rotzooi wordt. Een betere oplossing zou zijn om een IE11 custom stylesheet paraat te hebben.

#### Afbeeldingen uitzetten
Ik had daar een mooie oplossing voor, maar die oplossing valt wel allemaal onder een grid container. En IE11 vindt CSS grid niet zo tof. Dus als ik een afbeelding uit de dom zou halen blijft de container daaromheen normaliter gewoon overeind staan. Bij IE11 stort het in elkaar.

### Safari 

#### Muis / trackpad werkt niet?
Bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook. Helaas heb ik hier gewoon geen invloed op. Iemand anders had hetzelfde en we hebben nog geen oplossing omdat het echt in de browser lijkt te zitten.

### Firefox
#### Muis / trackpad werkt niet?
Bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook. Helaas heb ik hier gewoon geen invloed op. Iemand anders had hetzelfde en we hebben nog geen oplossing omdat het echt in de browser lijkt te zitten.

### Chrome

#### Muis / trackpad werkt niet?
Het gaat aardig goed volgens mij. Maar ik meer onderzoek willen doen naar "Skip to meaningfull content". Want ik zou alsnog helemaal gek worden als zo'n screenreader echt alles gaat opnoemen. Ik moet zeggen dat het allemaal aardig gaat, maar het kan zeker beter. Alt tags en dergelijke heb ik toegevoegd. Ik maak voor waarschijnlijk 90% gebruik van semantische HTML. Alleen om een echt een experience neer te kunnen zetten voor iemand die blind, slechtziend of iets dergelijks is zou ik het echt moeten testen en nader moeten onderzoeken.

#### Slow 3G 
Met een trage verbinding heb ik het probleem dat mijn afbeeldingen allemaal verwijzen naar een externe source. De client moet dus alsnog voor elke afbeeldingen een get request doen onderwater. Nou heb ik een een soort preload skeleton layout gemaakt tegen image reflow en om de gebruiker feedback te geven over het feit dat er iets aan gaat komen.

Dit ga ik nog verbeteren, maar andere vonden dit ook een best nette oplossing.

#### Javascript uitzetten
Als ik Javascript uitzet werkt alles nog, alleen ik kan de .loading class op mijn afbeeldingen er niet afhalen zodra de dom en of afbeeldingen geladen zijn. Nog geen ramp, want de afbeeldingen vallen over de animaties heen over het algemeen. Maar daar moet ik wel iets op gaan verzinnen.

#### Cookies niet accepteren 
Ik heb nog geen cookies om te kunnen accepteren.
#### Localstorage doet het niet

### Opera
#### Muis / trackpad werkt niet?
Bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook. Helaas heb ik hier gewoon geen invloed op. Iemand anders had hetzelfde en we hebben nog geen oplossing omdat het echt in de browser lijkt te zitten.

#### Slow 3G 
#### Javascript uitzetten
#### Cookies niet accepteren 
Ik heb nog geen cookies om te kunnen accepteren.
#### Localstorage doet het niet


### Devices
### Safari apple iPod touch iOS 6.1.3
###

### Screenreader Windows

#### Known bugs
* Navigatie zonder muis gaat lastig want bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook.

een beschrijving van de screenreader test
beschrijf hoe je de problemen hebt opgelost, of hoe je dit zou oplossen (met todo’s) als je genoeg tijd en budget zou hebben

