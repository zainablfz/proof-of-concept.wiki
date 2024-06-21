# HTML Validator

## Index pagina

<img width="1433" alt="Scherm­afbeelding 2024-06-20 om 21 32 09" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/0d7caf35-d66e-47ff-bbe2-5f75810a6605">

## Brew pagina

Voor de brew pagina krijg ik deze errors te zien. Dit komt omdat ik voor de `value` en `id` `<%= ingredient.id %>` heb gebruikt.
<img width="1349" alt="Scherm­afbeelding 2024-06-20 om 21 34 59" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/ee3570e8-5f30-4244-9a21-b193c4ee0cdf">

# Lighthouse

Ik heb een Lighthouse test gedaan voor performance en accessibility voor de index- en de brew pagina. 

## Index pagina

Voor deze pagina zijn de scores voor accessibility **100** en voor performance **94**
<img width="820" alt="Scherm­afbeelding 2024-06-20 om 20 57 48" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/f44d0f7c-ce5d-495c-9736-b12b96b75a76">

<img width="987" alt="Scherm­afbeelding 2024-06-20 om 20 57 23" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/c659ca02-0750-45de-9538-8e40c8a20a88">



## Brew pagina
Voor deze pagina zijn de scores voor accessibility **100** en voor performance **93**
<img width="888" alt="Scherm­afbeelding 2024-06-20 om 20 58 31" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/96373072-c898-4626-9fbf-bbd4faa16475">
<img width="990" alt="Scherm­afbeelding 2024-06-20 om 20 58 41" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/5e4dcc45-c159-4163-aea1-df89bd3e551e">

# Accessibility
Ik heb getest of alle interactieve elementen keyboard accessible zijn, aangezien dit een must have is voor de opdrachtgever. De interactieve elementen krijgen een blauwe omlijning zodat de gebruiker weet dat hij/zij op dat interactieve element is.
<img width="196" alt="Scherm­afbeelding 2024-06-21 om 11 33 12" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/38a0e1e8-3fc0-4127-bb88-407c9dc8fd0d">


# User Test | 📆 14-06-2024

### Taken

* Een potion brewen

### Scenario

Je vindt het leuk om in je vrije tijd games te spelen en komt op de Merlin Book's of Potions webgame. Brew een potion. 

## Testresultaten

### Tester 1:

Globale feedbackpunten:

* Initiële gedachte was om de ingrediënten te slepen naar de cauldron (drag & drop functie).
* Door het beginscherm duidelijk wat ik moet doen
* Meer informatie over de ingrediënten ?

Ze begon met het globaal bekijken van het beginscherm, waarbij zij al een idee kreeg wat zij moest gaan doen. Toen zij op de brew pagina terechtkwam, wilde zij een potion gaan maken met de verschillende ingrediënten. Om deze ingrediënten toe te voegen was haar eerste gedachte om deze te slepen naar de cauldron. Waardoor ik aan haar vroeg: **"Waarom dacht je dat je de ingrediënten kunt slepen naar de cauldron ipv erop te klikken om het toe te voegen?"** Hierop antwoordde zij dat door de grote cauldron op de pagina en de afbeelding van het ingrediënt zij dacht het hierin te kunnen slepen. Vervolgens vroeg ik door: **"Hoe denk jij dat dit duidelijker gedaan kan worden zodat jij/de gebruiker wel weet dat je erop kan klikken?"** Waarop zij antwoordde dat je instructies of iets dergelijks kan neerzetten zodat je weet hoe je een potion kan maken. 

***

### Tester 2: 

Globale feedbackpunten:
 
* Het beginscherm geeft duidelijk aan wat ik kan doen (zero state).
* Initiële gedachte was om de ingrediënten te slepen naar de cauldron (drag & drop functie).
* Wanneer ik op de ingrediënten klik is het niet duidelijk dat het aan het brewen is.
* Suggestie: misschien kan je instructies erbij zetten hoe ik een potion kan maken. 

Zij ging best snel door de game heen, waarbij zij ook eerst dacht dat er een drag-and-drop functionaliteit aanwezig was. Hierna kwam zij vrij snel achter dat dit ook gedaan kan worden door erop te klikken. Tijdens het toevoegen van de ingrediënten gaf zij aan dat ze niet zeker wist dat de potion nu aan het brewen is. Hierbij vroeg ik: **"Waarom denk je dat je momenteel geen potion aan het maken bent?"** Waarop zij antwoordde dat zij desondanks de feedback dat ze op de ingrediënten heeft geklikt, niet genoeg feedback krijgt of de potion nu aan het brewen is. Hierbij vroeg ik door: **"Wat zou het duidelijker maken dat je dit wel aan het doen bent?"** Hierop antwoordde zij dat ze graag iets had gezien in de cauldron qua feedback, zodat zij weet dat ze de ingrediënten daar aan het brewen is. 

# Tussentijdse meeting Merlin | 📆 14-06-2024

Op vrijdag 14 juni hebben mijn groepje en ik een tussentijdse meeting met Merlin.studios om te kijken wat de voortgang is en of er eventueel vragen zijn. Hier hebben wij ons werk kort gepresenteerd en hebben wij feedback gekregen op wat wij hebben gemaakt. 

**Algemene feedback**

* Tab-Indexes wil je liever vermijden en is eigenlijk niet bedoeld voor elementen die niet klikbaar zijn.
* Tip: als je overflow:auto; gebruikt, heb je geen scroll balkjes
* Nog een paar dagen! Zorg dat de belangrijkste elementen erin zitten (het brouwen en het resultaat) en daag jezelf uit om nog iets uitdagends of persoonlijks toe te voegen om het eigen te maken, succes!

**Persoonlijke feedback**

* De intro-animatie voorspelt een levendige experience, probeer dit door te zetten in de rest van de site.
* Kijk nog even naar de layout van de site, misschien kan je dingen verplaatsen en spacings aanpassen om er een werkend geheel van te maken. 
* Goed dat je een error state hebt toegevoegd (You need 2 or more ingredients to brew a potion), misschien kan je deze error beter stylen zodat hij beter bij de pagina past, of er misschien een state van maken binnen de experience (bijvoorbeeld Toast UI Element)


# Sprint review | 📆 19-06-2024

Vandaag zijn ik en mijn groepje naar Merlin.studios geweest voor de sprint review. Hier hebben wij ons werk gepresenteerd en hebben wij feedback gekregen op wat we hebben gemaakt.

**Persoonlijke feedback**

* Leuk dat je wat animaties hebt toegevoegd aan de card
* Nice Toast Animation
* Goed dat je jezelf hebt uitgedaagd om dragging toe te voegen aan de cauldron
* Heeft zichzelf uitgedaagd in animaties

* Design is veilig
* Mist lijst met ingrediënten en recipe book

