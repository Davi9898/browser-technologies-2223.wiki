Deze opdracht bestaat uit twee deelopdrachten. Jullie gaan hier in groepjes aan werken. Hiervoor zijn jullie ingedeeld.
Morgenmiddag presenteren jullie je bevindingen aan de klas.

## 🛹 Deel 1: NPM install Progressive-Enhancement

Leg in eigen woorden uit wat Progressive Enancement is en geef voorbeelden
Visualiseer Progressive Enhancement met een eigen metafoor (geen skateboard, roltrap of M&M)
Presenteer je onderzoek op een webpagina op Github.

## Doel van deze opdracht

Het doel van deze opdracht is onderzoeken wat Progressive Enhancement is.

## Criteria

- Leg in eigen woorden uit wat Progressive Enancement is en geef voorbeelden
- Visualiseer Progressive Enhancement met een eigen metafoor. (geen skateboard, roltrap of M&M)
- Presenteer je onderzoek op een webpagina op Github
- Neem bronnen die je hebt gebruikt op in de pagina (footer?)

### Leg in eigen woorden uit wat Progressive Enhancement is en geef voorbeelden
Progressive enhancement is een design benadering in webdevelopment dat focus biedt op het bouwen van website die werken moeten werken voor iedereen.
Het mag dus niet uitmaken of de gebruiker de website bezoekt met een telefoon of op een desktop. En ongeacht welke browser er gebruikt wordt. Je begint met het maken van een basic functionele website, en vervolgens voeg je meer geadvanceerdere features toe en functionaliteit boven op de vorige laag. Maar de basic website moet dus altijd te bedienen zijn door de gebruiker. De eerste laag kan zijn HTML, de tweede laag CSS en de derde laag JavaScript. Door dit toe te passen kunnen we er voor zorgen dat de websites die we maken altijd toegankelijk zijn voor onze gebruikers.

Voorbeelden hiervan zijn:
* Als de HTTP request voor de JavaScript succeed: Als de connectie weggaat voordat JavaScript geladen is, dan is er dus geen JavaScript.
* Corporate Firewall die JavaScript blokkeert
* ISP or Mobile Operator onderbreken soms JavaScript. Ze voegen soms ads toe aan je script en blocken jQuery of Comcast
* Microbrowsers: Als iemand jouw URL in een microbrowser plakt en er moet een preview getoond worden duurt jouw meerde MB client lang om te booten.
* Sommige mensen hebben oprecht JavaScript uitstaan, bijvoorbeeld om veiligheidsredenen. Zo'n 1.1% van de mensen ontvangt niet de JavaScript enhancements.
* Gebruikers hebben chrome's data saver aan wat er voor kan zorgen dat scripting disabled wordt
* Chrome extensies kunnen invloed hebben op de DOM en op scripts(adblocker)
* Support een browser je Js + Css wel. Er zijn soms nieuwere functies die niet op elk browser beschikbaar zijn.

Al met al is het dus een goed idee om Progressive Enhancement in acht te nemen wanneer je een website designed en developed.

# Metafoor
Een leuke metafoor die ik vond passen bij progressive Enhancement is het Matroesjka poppetje. Wanneer je een laagje van het poppetje afhaalt blijft er nog een poppetje over. Deze kan er anders uitzien maar doet inprincipe precies het zelfde. 


![Group 4 (2)](https://user-images.githubusercontent.com/76910947/227212353-a2f01623-58db-44b6-8807-1bc096619498.svg)




### Resources
https://gds.blog.gov.uk/2013/10/21/how-many-people-are-missing-out-on-javascript-enhancement/
https://www.kryogenix.org/code/browser/everyonehasjs.html


## Deel 2: 💔 Breek het Web

Het Web laten 'breken' door features van het platform bewust uit te zetten. Images, custom fonts, JavaScript, kleur, breedband internet.

## Doel van deze opdracht

Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.
Omdat ik deze week ziek ben onderzoek ik twee features zelf. Helaas kan ik de presentaties niet bijwonen. 

### JavaScript
Ik onderzoek in dit gedeelte wat er gebeurt als je JavaScript niet aan hebt staan wanneer je als gebruiker op een website belandt. 

### Hoe zet je JavaScript uit.

1. Apps icon. (Google) Chrome. . If unavailable, swipe up from the center of the display then tap. Chrome. .
2. Tap the. Menu icon. (upper-right).
3. Tap. Settings. .
4. From the Advanced section, tap. Site settings. .
5. Tap. JavaScript. .
6. Tap the. JavaScript switch. to turn on or off .

Wanneer een gebruiker JavaScript niet uit heeft staan en de website is designed met progressive enhancement dan zou de gebruiker de website nog gewoon moeten kunnen gebruiken. Als de website niet volgens Progressive enhancement is designed dan vallen vele functies van de website uit. Je kan dit zien door bijvoorbeeld naar Youtube te gaan. Zo'n grote website als Youtube is eigenlijk al niet meer te bedienen als je JavaScript uit zet. Best slecht eigenlijk want het is een groot bedrijf. Developers moeten fallbacks hiervoor maken zodat bijvoorbeeld een carrousel een long list wordt of dat een form input validation de form gewoon verstuurd zonder validatie te returnen naar de gebruiker.

### Content blockers en ad blockers: wat blokkeren ze precies?
Content blockers en ad blockers zijn tools die er voor zorgen dat ongewilde content die verschijnt op websites die je bezoekt, geblockt worden. Ze proberen de gebruikerservaring te verbeteren van de gebruiker.
**Adblockers** richten zich voornamelijk op adverterende content zoals: banners, pop-ups en video advertenties. De tools gebruiken filters die de code analyseren en elementen detecteren die een match tonen van patterns van adverterende content. Hierdoor zorgen ze ervoor dat de content geblocked wordt. 
**Contentblockers** zijn een meer general block die zich richten op van alles: content(ads), scripts, cookies en trackers. Deze kunnen er voor zorgen dat je webpage slomer is of je privacy in gevaar brengen. Content blockers gebruiken meestal een blacklist of een whitelist om duidelijk te maken welke soorten content toegestaan zijn en welke niet.
Allebei de blockers werken door het onderscheppen van web page requests en de responses hiervan modificeren. Het zijn vaak of browser extensies of applications.

### Resources:
https://developer.apple.com/documentation/safariservices/content_blocker_extensions
https://www.pcmag.com/news/what-are-ad-blockers-and-how-do-they-work
