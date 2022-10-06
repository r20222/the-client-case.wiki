* Analyseren

Het Analyseren van de opdracht was/is een heel belangrijk onderdeel. Aan het begin mocht iedereen een bedrijf kiezen waar je een opdracht voor zou willen doen. Ik heb gekozen voor Vini Mini: [Vini Mini](https://vinimini.nl/). Vini Mini heeft als doel om voedselallergieën in kinderen en toekomstige generaties te voorkomen. We hebben op school een briefing hierover gehad van Jozien Boersma en Laurie Lancee. Na deze briefing wisten we veel meer over wat Vini Mini is en wat ze willen. Hier hebben mijn groepje en ik een debriefing over geschreven en opgestuurd naar de opdrachtgevers. Deze debriefing is te vinden in Microsoft Teams. Verder heb ik bij het Analyseren de huidige website van Vini Mini doorgenomen en ook de styleguide/brandboek bekeken waarin staat welke kleuren en plaatjes we kunnen gaan gebruiken voor het ontwerp. Helaas is het bestand een beetje onscherp en is het niet te lezen wat de kleurcodes zijn, en kunnen de afbeeldingen ook niet gemakkelijk uit dit bestand worden gehaald. Iedereen in ons groepje moest een user-story kiezen en moet deze individueel gaan uitwerken. Ik heb de volgende user-story gekozen: Als ouder wil ik bij het openen van Mijn Vini Mini persoonlijk advies behorende bij de betreffende dag kunnen lezen, zodat de kans op een allergische reactie bij mijn kind kleiner wordt: [User-Story](https://github.com/fdnd-agency/vini-mini/issues/11). Ik had gelijk een idee, namelijk dat je gelijk na het inloggen een in het oog vallende notificatiescherm krijgt met de datum en de belangrijke mededelingen van dat moment. 

* Ontwerpen

Ik heb een aantal schetsen gemaakt met een aantal ideeën die ik heb om deze user-story te gaan uitwerken.

![IMG_20220928_161950](https://user-images.githubusercontent.com/101579892/192804720-22b26a06-4158-4ca8-af95-42bc03f2a8b5.jpg)
![IMG_20220928_162028](https://user-images.githubusercontent.com/101579892/192805831-9800216f-a621-4e68-aa55-65f897b5bdba.jpg)
![IMG_20220928_161914](https://user-images.githubusercontent.com/101579892/192805867-a69f5fe4-3ec6-47df-805f-df45798c9548.jpg)

Bij deze schetsen heb ik het als grootste en in het midden de belangrijke notificaties gezet. Ook dacht ik dat het handig is om een agenda te hebben en dat daar belangrijke dagen zijn omcirkeld die je dan eventueel weer kan aanklikken met de notificatie erbij. Ook heb ik een knopje met dagboek toegevoegd en een chat functie omdat ik heb begrepen uit de briefing dat daar ook behoefte aan was zodat ouders makkelijk contact op kunnen nemen met elkaar. In deze schetsen heb ik ook al nagedacht over kleinere schermen.

Na deze schetsen te hebben gemaakt leek de laatste mij het beste, dus die ben ik gaan uitwerken als HiFi-wireframe op Figma. Zie hieronder het resultaat:
![image](https://user-images.githubusercontent.com/101579892/192807484-a6a4faf6-09fc-49e2-bacf-a7803298e6e4.png)

De plaatjes van agenda, dagboek, feitjes en berichten heb ik gehaald van pixabay.com.
Ik heb drie mensen gevraagd om feedback op deze HiFi-wireframe, ze vonden het mooi. Ik heb feedback gekregen dat het misschien mooier is om alle hoeken een beetje rond te maken en icoontjes te zoeken die een beetje in de zelfde stijl zijn. Dus ik heb mijn wireframe aangepast. **Het vinden van icoontjes die goed bij elkaar passen is mij nog niet gelukt, maar misschien vind ik die later nog.** Hieronder een foto van mijn aangepaste wireframe:
![image](https://user-images.githubusercontent.com/101579892/193764669-b7a74c93-8c7a-43d7-8807-7af69e21f3bc.png)



Hieronder zie je mijn breakdown schets met pseudo-code:

![IMG_20220928_171035](https://user-images.githubusercontent.com/101579892/192818477-44af18a4-08dc-473f-bc5e-88a80af35296.jpg)


* Bouwen

Het opzetten van de html vond ik niet zo moeilijk. Het maken van de CSS vond ik wel moeilijk. Ik dacht na de grid opdrachten om het misschien te gaan maken met grid, maar dat is nog niet gelukt. Dus ik heb het tot nu toe gemaakt zonder grid. **Het lukt mij nog niet om de blauwe inline-blocks netjes op een lijn naast elkaar te zetten. Ook snap ik nog niet hoe ik een navigatie uitklap menu maak. Ook snap ik niet waarom de plaatjes niet in het midden van de blauwe blokjes komen te staan. Met padding en margin lijkt dit niet te lukken...**

Het is mij nu gelukt om de woorden boven de blauwe inline-blocks te zetten door elk woord een id te geven en aan te geven in CSS welke positie die nodig heeft. Bekijk de code hieronder:
```HTML
<ul class="woorden">
    <li id="kalender">Agenda</li>
    <li id="dagboek">Dagboek</li>
    <li id="vraagteken">Feitjes</li>
    <li id="berichten">Berichten</li>
</ul>
```
```CSS
#kalender {
right: 120px;
}
#dagboek {
 left: 450px;
}
#vraagteken {
 right: 500px;
}
#berichten {
 left: 80px;
}
```

Ik denk alleen dat er wel een makkelijkere manier moet zijn om dit te maken, misschien grid???

Zo ziet het er op dit moment uit:
![image](https://user-images.githubusercontent.com/101579892/194351728-751e94a3-d2ae-4b3e-a946-89c4ff0ea935.png)


* Integreren
* Testen