## Analyseren

Het Analyseren van de opdracht was/is een heel belangrijk onderdeel. Aan het begin mocht iedereen een bedrijf kiezen waar je een opdracht voor zou willen doen. Ik heb gekozen voor Vini Mini: [Vini Mini](https://vinimini.nl/). Vini Mini heeft als doel om voedselallergieën in kinderen en toekomstige generaties te voorkomen. We hebben op school een briefing hierover gehad van Jozien Boersma en Laurie Lancee. Na deze briefing wisten we veel meer over wat Vini Mini is en wat ze willen. Hier hebben mijn groepje en ik een debriefing over geschreven en opgestuurd naar de opdrachtgevers. Deze debriefing is te vinden in Microsoft Teams. Verder heb ik bij het Analyseren de huidige website van Vini Mini doorgenomen en ook de styleguide/brandboek bekeken waarin staat welke kleuren en plaatjes we kunnen gaan gebruiken voor het ontwerp. Helaas is het bestand een beetje onscherp en is het niet te lezen wat de kleurcodes zijn, en kunnen de afbeeldingen ook niet gemakkelijk uit dit bestand worden gehaald. Iedereen in ons groepje moest een user-story kiezen en moet deze individueel gaan uitwerken. Ik heb de volgende user-story gekozen: Als ouder wil ik bij het openen van Mijn Vini Mini persoonlijk advies behorende bij de betreffende dag kunnen lezen, zodat de kans op een allergische reactie bij mijn kind kleiner wordt: [User-Story](https://github.com/fdnd-agency/vini-mini/issues/11). Ik had gelijk een idee, namelijk dat je gelijk na het inloggen een in het oog vallende notificatiescherm krijgt met de datum en de belangrijke mededelingen van dat moment. 

## Ontwerpen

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


## Bouwen

Het opzetten van de html vond ik niet zo moeilijk. Het maken van de CSS vond ik wel moeilijk. Ik dacht na de grid opdrachten om het misschien te gaan maken met grid, maar dat is nog niet gelukt. Dus ik heb het tot nu toe gemaakt zonder grid. 

Het was gelukt om de woorden boven de blauwe inline-blocks te zetten door elk woord een id te geven en aan te geven in CSS welke positie die nodig heeft. Bekijk de code hieronder (later heb ik dit helemaal veranderd en verwijderd, bekijk beschrijving hieronder):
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

Zo ziet het er op dat moment uit:
![image](https://user-images.githubusercontent.com/101579892/194351728-751e94a3-d2ae-4b3e-a946-89c4ff0ea935.png)

**Het lukt mij nog niet om de blauwe inline-blocks netjes op een lijn naast elkaar te zetten. **

Dit is mij uiteindelijk wel gelukt met flexbox. Wel heb ik het design nu iets anders namelijk dat het woord in het blauwe vierkantje komt te staan. En ik heb het woord en het plaatje in een link element gezet. Door de link een flex-direction: column te geven kwam het woord boven het plaatje te staan. na dit en nog wat aanpassingen kwam het er zo uit te zien:
![image](https://user-images.githubusercontent.com/101579892/194755095-88342c87-5dff-48b9-a2ae-8b9d457d9960.png)

Op dit plaatje is nog te zien dat het meer naar rechts is dan links, dus nog niet helemaal mooi in het midden. Dit bleek uiteindelijk te liggen aan de `<ul></ul>` en `<li></li>` elementen. Omdat het een list was ging die automatisch al iets verder van de linkerkant afstaan. Door deze list elementen te vervangen door `<div></div>` elementen kon dit worden opgelost. Maar achteraf had ik ook de padding van deze elementen naar 0 kunnen zetten, omdat dit dit kwam door de standaard padding waarde van ul en li.

De notificatie div heb ik vervangen door section, hierdoor is er geen class meer nodig. De span elementen die ik had gebruikt heb ik vervangen met h2 en een p element, en de datum staat in een span element, om zo beter te voldoen aan de html semantics. Bekijk de code hieronder:
```HTML 
<section>
        <h2>Mededelingen van vandaag</h2>
        <span>10-10-2022</span>
        <p>Geef vandaag pinda aan uw kind.<br>(Persoonlijk advies van deze dag)</p>
</section>
```


**Ik snap niet hoe ik een navigatie uitklap menu maak.**

Dit moet ik nog leren.

**Ik snap niet waarom de plaatjes niet in het midden van de blauwe blokjes komen te staan. Met padding en margin lijkt dit niet te lukken...**

Dit is uiteindelijk wel goed gekomen door flexbox te gebruiken. Wel wordt het plaatje van het vraagteken iets uitgerekt. Maar dat vind ik voor nu geen probleem.


**uitklap icoontje**

Ik heb nu ook het juiste icoontje gevonden voor de navigatie op google material symbols. Eerst wilde dit icoontje alleen maar onder de menu items komen te staan. dit kwam doordat `<a>` in CSS nog flex-direction: column had staan. Dit kwam omdat ik dat erin had gezet voor de blauwe vierkantjes. Door de blauwe vierkanten een eigen class te geven kon flex-direction: column weg uit a en kwam het uitklappijltje netjes naast de nav items. 

Inmiddels heb ik het icoontje weer verwijderd omdat het niet netjes was dat het een button was binnen een link element. Dus ik heb een nieuw plaatje gevonden en die er als img met class="pijltje" erin gezet:
```HTML
<li><a href="">Voor Mini <img class="pijltje" src="assets/img/pijltje.webp"></a></li>
```

Zo ziet mijn meest geupdate versie eruit op 09-10-2022:
![image](https://user-images.githubusercontent.com/101579892/194756121-59a7fff3-6b96-4018-ba20-5bb53ea8d6a9.png)

Ik heb van de docent feedback gehad op mijn HTML code en heb hier ook gelijk iets mee gedaan, ik heb uitleg toegevoegd over de pagina. Zoals wat wat is en wat je ermee kan. Nu ziet het er zo uit(helaas past de hele pagina nu niet meer op 1 screenshot):
![image](https://user-images.githubusercontent.com/101579892/194884217-720d9176-3a4b-4803-a85a-e2dd31871af8.png)

Ik heb gisterenmiddag weer een aantal wijzigingen toegevoegd. Nu staat alles netjes op een pagina, en ik heb ook een mediaquery toegevoegd zodat je de website kan bekijken op een telefoon.

zo ziet mijn meest geupdate versie eruit:
![image](https://user-images.githubusercontent.com/101579892/195023437-3b72a848-c483-451e-92cc-347b46fb60d4.png)

En hieronder zie je hoe het eruit ziet met een mediaquery op een telefoon:
![image](https://user-images.githubusercontent.com/101579892/195048878-75d86cc4-eb72-44a5-ae37-c2edd56348dc.png)

```CSS
@media screen and (max-width: 1133px)
```
Het breakpoint van de mediaquery heb ik laten zijn bij 1133px.

Ik heb de menu items laten verdwijnen door de volgende code te gebruiken:
```CSS
nav > ul > li:nth-child(2) {
        display:none;
      }
```
En andersom heb ik ook het menu item laten verschijnen.

Door bovenaan de nav items position: fixed te geven blijven ze bij het scrollen bovenin hangen.
Ik heb in de html een div gemaakt zodat de achtergrond van de nav wit is en ook meescrollt naar onderen. Door de andere items een z-index van -1 te geven was het mij gelukt om deze items eronder te laten verdwijnen.

```CSS
#witte-achtergrond {
        background-color: white;
        position: fixed;
        width: 100%;
        height:140px;
        margin-top:-20px;
        margin-left:-10px;
    } 
```






## Integreren

De website pagina staat nu online op: [the-client-case-vini-mini](https://r20222.github.io/the-client-case/)

## Testen

Op de vrijdag met code review heeft een klasgenoot mijn website getest en de code gecontroleerd en hierover issues gepost. Veel van deze issues heb ik al opgelost. Ik was onder andere bij img een alt attribute vergeten met korte uitleg van de afbeelding. Ook was er een issue over html semantics waardoor ik de div in section heb veranderd en span in h1 en h2. Ook had ik een issue dat je in het link element naar de CSS stylesheet geen type="text/css" hoeft te zetten. Dit is omdat CSS de enige soort stylesheet is waar je naar zou kunnen verwijzen, dus het is helemaal onnnodig en beter om die er niet in te vermelden.