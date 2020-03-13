Schrijf een Readme met:
een beschrijving van alle features die je hebt getest

## Vooraf
Ik heb mijn PWA project onder de loep genomen omdat WAFS natuurlijk totaal client-side draait, dus daar gaan we al de mist in. En het Oba prototype wat ik samen met Ramon en Lennart heb gemaakt, draait nog niet in een web-omgeving omdat we bezig zijn geweest met de voice assistent.

## Features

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
Navigatie zonder muis gaat lastig want bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook. Helaas heb ik hier gewoon geen invloed op. Iemand anders had hetzelfde en we hebben nog geen oplossing omdat het echt in de browser lijkt te zitten.

### een beschrijving van de Devices en browsers waar je op hebt getest
### IE11
### Safari 
### Firefox
### Chrome
### Edge

### Safari apple iPod touch iOS 6.1.3
###

### Screenreader Windows

#### Known bugs
* Navigatie zonder muis gaat lastig want bij Safari moet je het navigeren met tabs handmatig aanzetten... idem dito met Firefox maar dan alleen Firefox op een macbook.

een beschrijving van de screenreader test
beschrijf hoe je de problemen hebt opgelost, of hoe je dit zou oplossen (met todo’s) als je genoeg tijd en budget zou hebben

