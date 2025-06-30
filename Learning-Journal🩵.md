# Semester 2

## Sprint 7 (Connect Your Tribe)

### Maandag 3 februari (week 1)
[Sprint planning](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/sprint-planning.md) gedaan waarbij ik de leertaken en de werkwijze van het aankomende semester uitgelegd heb gekregen --> Connect Your Tribe.
Vandaag heb ik mijn visitekaartje dynamisch gemaakt aan de hand van NodeJS.
Wat heb ik gedaan?
- Planning gemaakt voor aankomende sprint;
- [WHOIS API](https://fdnd.directus.app/items/person/?fields=*,squads.squad_id.name,squads.squad_id.cohort&filter=%7B%22_and%22:%5B%7B%22squads%22:%7B%22squad_id%22:%7B%22tribe%22:%7B%22name%22:%22FDND%20Jaar%201%22%7D%7D%7D%7D,%7B%22squads%22:%7B%22squad_id%22:%7B%22cohort%22:%222425%22%7D%7D%7D%5D%7D&sort=name) bekeken data opgehaald van alleen mijzelf;
- NodeJS helemaal klaargezet en geleerd hoe ik met bijvoorbeeld npm moet werken;
- Deze data haal je op met een fetch.

### Woensdag 5 februari
Vandaag heb ik extra uitleg gekregen over hoe ik een visitekaartje met JSON, NodeJS, Express en Liquid kan bouwen. Ik heb bijvoorbeeld geleerd hoe ik routes en views moet aanmaken in NodeJS. Daarnaast heb ik geleerd hoe ik te werk kan gaan met [liquid filters](https://liquidjs.com/filters/overview.html). Je kan namelijk binnen liquid filteren op bijvoorbeeld leeftijd. 

### Vrijdag 7 februari
Vandaag hebben we een Code/Design-review gedaan over de NodeJS-code van mijn gemaakte [visitekaartje](connect-your-tribe-profile-card-wufv.onrender.com). Het was zeer interessant om te zien wat andere mensen al konden maken.

-----------------------

### Maandag 10 februari (week 2)
We hebben verschillende dingen gedaan vandaag. We moeten nu namelijk samenwerken in teams en dat vergt meer structuur. 
- We hebben de opdracht geanalyseerd
- We hebben een team canvas gemaakt
- We hebben onze eigen repo opgesteld (we werken de eerste week nog aan onze eigen versie van de website) en we hebben de ontwikkelomgeving gemaakt met de bijbehorende data uit de WHOIS API.
- We hebben geleerd hoe je moet [filteren](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/squad-page-ontwerpen.md#filteren) en [sorteren](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/squad-page-ontwerpen.md#sorteren). Je kan bijvoorbeeld sorteren op geboortedag.
- We hebben geschetst (convergeren/divergeren)

### Woensdag 12 februari
Ik heb een Workshop gevolgd over het filteren en sorteren van data met query parameters en hoe je de data kan gebruiken voor Routes en Views. Ook heb ik uitgelegd gekregen hoe ik een [URL design](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/filteren-en-sorteren.md#url-design) kan veranderen. Ook heb ik verder gebouwd aan mijn code om een goede site neer te zetten. Ik heb [uitgeschreven](https://github.com/saschavanvliet/connect-your-tribe-squad-page/issues/7#issuecomment-2657903294) hoe alles in Directus en NodeJS werkt.

### Vrijdag 14 februari
Code/Design-review over het design van mijn [squad pagina](https://connect-your-tribe-squad-page-dk0o.onrender.com/).

--------------------

Vakantie (week 3)

### Maandag 24 februari (week 4)
Vandaag heb ik een workshop bijgewoond over het [POSTen](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/user-generated-content.md#oefenen-met-een-post) van data. We moeten nu onze oude code achterwege laten (kill your darlings) en we beginnen met een nieuwe gezamenlijke website. We werken in hetzelfde groepje als die van vorige week en ik werk samen met Renzo en Safae. We hebben een ontwerp gekozen en elementen van iedereen hierin meegenomen.

### Woensdag 26 februari 
Vandaag hebben we een wrapup gedaan (+standup) om te kijken hoe ver we samen zijn gekomen met de website. Daarnaast is het fijn om even te kijken of er groepsleden zijn die nog hulp nodig hebben met bepaalde dingen. 

### Vrijdag 28 februari
Vandaag hadden we weer een expo voorbereid waarin we de [gezamenlijke website](https://connect-your-tribe-team-squad-page-0i5a.onrender.com/) hebben getoond. We hadden daarnaast nog een retrospect waarbij we terugkijken op sprint 7. We hebben bewijslast verzameld voor Samenwerken, Probleemoplossend vermogen en Lerend vermogen. Voor Lerend Vermogen kregen we een vragenlijst mee waarmee we vervolgens konden kijken hoe ver we waren met Javascript.

<details><summary>Vragenlijst JavaScript februari 2025</summary>

39 punten!!

0 pnt - Ik ben hier nog niet aan toe gekomen 🫣

1 pnt - Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is 😅

2 pnt - Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen 🤓

3 pnt - I got this 🍗

1. Ik kan uitleggen wat NodeJS is en waarvoor het gebruikt wordt: 2 punten

2. Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt: 1 punt

3. Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js: 3 punten

4. Ik kan met commando’s in de terminal een NodeJS project stoppen en starten: 3 punten

5. Ik weet waarom ik mijn NodeJS project regelmatig moet herstarten en kan dit uitleggen: 3 punten

6. Ik heb een strategie voor debuggen inNodeJS: 1 punt

7. Ik kan uitleggen wat Express.js doet en waarom het nodig is om met NodeJS een website te bouwen: 1 punt

8. Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken: 2 punten

9. Ik weet wat request en response argumenten zijn in een functie voor het laden van data: 2 punten

10. Ik heb gebruik gemaakt van een request parameter om specifieke data te laden: 1 punt

11. Ik kan uitleggen wat Liquid doet en waarom het nodig is om met Express.js een website te maken: 2 punten

12. Ik weet hoe ik data naar Liquid verstuur om dit te gebruiken bij het renderen van een pagina: 1 punt

13. Ik weet hoe ik Liquid filters toe kan passen en waar ik kan vinden hoe die werken: 1 punten

14. Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een Liquid view: 3 punten

15. Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een Liquid view omHTML te renderen: 2 punten

16. Ik kan in Liquid een controle maken waarmee de avatar niet getoond wordt als deze niet in whois.fdnd.nl is ingevuld: 1 punt

17. Ik heb een strategie voor debuggen in Liquid: 1 punt

18. Ik kan data fetchen uit eenREST API: 2 punten

19. Ik snap het verschil tussen HTTP requests van de methodes GET en POST: 3 punten

20. Ik kan data uit eenREST API filteren of sorteren: 1 punt

21. Ik snap wat het async keyword doet in JavaScript-code: 2 punten

22. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON: 0 punten

23. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten: 1 punt

24. Ik kan formulier data die is ge-POST opslaan ineen variabele op de server en gebruiken bij het renderen van een pagina: 0 punten

25. Ik kan formulierdata die is ge-POST door middelvan een POST of PATCH HTTP request opslaan in de REST API: 0 punten

</details>

----------------

## Sprint 8 (Server Side Rendering)

### Maandag 3 maart (week 1)
Sprintplanning gehad over Server-Side Rendering met uitleg over de leertaak en de werkwijze. Deze sprint is erg kort en is vooral gericht op het correct ophalen van data. Wat heb ik gedaan?
- Opdrachtgever gekozen: Bieb in Bloei
- Briefing voorbereid en vervolgens de [debriefing](https://github.com/saschavanvliet/server-side-rendering-server-side-website?tab=readme-ov-file#debriefing-opdrachtgever) gemaakt en opgestuurd naar de opdrachtgever.
- Schetsen gemaakt 

### Woensdag 5 maart
Data gefetcht uit Directus met JSON-data van Bieb in Bloei. Workshop gevolgd over het fetchen van data en hoe je dit kan gebruiken in Liquid om HTML te renderen.

### Vrijdag 7 maart
Ik heb een Code/Design-review gedaan om te testen of de [website](https://server-side-rendering-server-side-website-dkla.onrender.com/) enigzins oke is. Mijn website is niet visueel heel goed gestyled nog, maar ik heb wel de juiste kleuren geimplementeerd in een stylesheet dat tot stand is gekomen uit een bestaande styleguide.

----------------

### Maandag 10 maart (week 2)
Workshop gevolgd over Routing, Request en Response over URL design, Routes en Request parameters gebruiken om data te laden.

### Woensdag 12 maart
Workshop gevolgd data mapping over het bewerken van een JSON object in Liquid met `map`, `append`, `replace` en meer.

### Vrijdag 14 maart
Vandaag hebben we een retrospect gedaan waarbij we terugkijken op sprint 8. Ik heb in Portflow gereflecteerd op Methodisch handelen, Communiceren en Probleemoplossend vermogen

-----------

## Sprint 9 (The Web is For Everyone)

### Maandag 17 maart (week 1)

Sprintplanning:

- Repo klaargezet
- Planning maken
- Projectboard maken en sprint review verwerken
- [UGC & Progressive Enhancement](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/user-generated-content.md)

### Woensdag 19 maart
Workshop over [UI states](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/ui-states.md). Als je een user interactie ontwerpt met een POST (zoals het opslaan van stekjes) is het belangrijk dat de gebruiker weet dat er iets daadwerkelijk wordt geladen. Je kan dan bijvoorbeeld een loading state maken. Ik was niet bij deze workshop, dus ik zou graag dit nog willen leren en implementeren in mijn website.

### Vrijdag 21 maart
Er stond een [code/design ](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/code-design-review-ui-states.md) review op het programma over het POSTen, maar helaas was ik ziek. 
- Testen op verschillende devices

------------------

### Maandag 24 maart (week 2)
Workshop gevolgd Progressive Enhancement deeltaak over het ontwerpen en bouwen van een website volgens het principe van [Progressive Enhancement](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md). Ik heb drie mini [interacties](saschavanvliet.github.io/progressive-enhancement/) progressive enhanced gemaakt. Repo: https://github.com/saschavanvliet/progressive-enhancement.

### Woensdag 26 maart
Ik heb vandaag een interessante workshop gevolgd over Browsers en Feature detection over browsers en hoe je kunt testen welke techniek je kan gebruiken in een browser. In Css kan je bijvoorbeeld @supports gebruiken om te kijken of een browser een bepaalde property ondersteunt.

### Vrijdag 28 maart
Code/Design Review gedaan met verschillende apparaten om te testen of de website toegankelijk is op oudere apparaten. Zo heb ik geleerd dat niet alles werkt in een oude website. 

------------

### Maandag 31 maart (Week 3)
Workshop gevolgd Client-Side Fetch met Server-side partials over het client-side fetchen van data volgens het principe van Progressive Enhancement. PE is belangrijk omdat een website ten allen tijden moet kunnen functioneren. Ik heb geleerd hoe ik beter in lagen kan werken en ik snap nu het nut van op deze manier werken beter. 

### Woensdag 2 april
Vandaag heb ik in de wrap-up mijn sprint review voorbereid door een READme te schrijven en door de laatste puntjes op de i te zetten. 

### Donderdag 3 april
Ik heb een [sprint review](https://github.com/saschavanvliet/the-web-is-for-everyone-interactive-functionality/issues/12) gedaan met mijn opdrachtgever. 

### Vrijdag 4 april
Het is de laatste dag van de sprint en dat betekent: Retrospect. We kijken dan terug op de afgelopen 3 sprints en we bereiden het assessment voor. Ik heb gereflecteerd op Methodisch handelen, Communiceren en Probleemoplossend vermogen. Ik heb ook weer gereflecteerd op mijn JavaScript-kennis aan de hand van de volgende vragenlijst:

<details><summary>Vragenlijst JavaScript april 2025</summary>

 47 punten!!

0 pnt - Ik ben hier nog niet aan toe gekomen 🫣

1 pnt - Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is 😅

2 pnt - Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen 🤓

3 pnt - I got this 🍗

1. Ik kan uitleggen wat NodeJS is en waarvoor het gebruikt wordt: 2 punten

2. Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt: 2 punten

3. Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js: 3 punten

4. Ik kan met commando’s in de terminal een NodeJS project stoppen en starten: 3 punten

5. Ik weet waarom ik mijn NodeJS project regelmatig moet herstarten en kan dit uitleggen: 3 punten

6. Ik heb een strategie voor debuggen inNodeJS: 1 punt

7. Ik kan uitleggen wat Express.js doet en waarom het nodig is om met NodeJS een website te bouwen: 2 punt

8. Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken: 2 punten

9. Ik weet wat request en response argumenten zijn in een functie voor het laden van data: 2 punten

10. Ik heb gebruik gemaakt van een request parameter om specifieke data te laden: 1 punt

11. Ik kan uitleggen wat Liquid doet en waarom het nodig is om met Express.js een website te maken: 2 punten

12. Ik weet hoe ik data naar Liquid verstuur om dit te gebruiken bij het renderen van een pagina: 1 punt

13. Ik weet hoe ik Liquid filters toe kan passen en waar ik kan vinden hoe die werken: 1 punten

14. Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een Liquid view: 3 punten

15. Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een Liquid view om HTML te renderen: 3 punten

16. Ik kan in Liquid een controle maken waarmee de avatar niet getoond wordt als deze niet in whois.fdnd.nl is ingevuld: 2 punten

17. Ik heb een strategie voor debuggen in Liquid: 1 punt

18. Ik kan data fetchen uit eenREST API: 2 punten

19. Ik snap het verschil tussen HTTP requests van de methodes GET en POST: 3 punten

20. Ik kan data uit eenREST API filteren of sorteren: 1 punt

21. Ik snap wat het async keyword doet in JavaScript-code: 3 punten

22. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON: 0 punten

23. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten: 2 punt

24. Ik kan formulier data die is ge-POST opslaan in een variabele op de server en gebruiken bij het renderen van een pagina: 1 punt

25. Ik kan formulierdata die is ge-POST door middel van een POST of PATCH HTTP request opslaan in de REST API: 2 punten

</details>

--------------

## Sprint 10 (User Experience)

### Maandag 14 april (Week 1)
Sprintplanning over User Experience met uitleg over de leertaak en de werkwijze

### Woensdag 16 april
Presentaties deeltaak Performance audit over het rapporteren van de onderzoekresultaten van de Performance Test.
Workshop Layout Shift over het ontwerpen en bouwen websites waarbij de layout niet verspringt bij het laden van content

---------------

### Dinsdag 22 april (Week 2)
Workshop Perceived Performance over lazy loading, loading states en hoe je er voor kan zorgen dat gebruikers een website als snel ervaren,

### Woensdag 23 april
Workshop Responsive Images over hoe je images kunt gebruiken in je website volgens het principe van Progressive Enhancement,

### Vrijdag 25 april
Code en design review krijg feedback op de code en ontwerp van je enhanced website, inloop 9:00, start 9:30 (Suus)

-------------

Meivakantie 

-------------

### Dinsdag 6 mei (Week 4)
Workshop Client-Side scripting voor UX over het toepassen van view-transitions als de ui state in je website moet veranderen,

### Woensdag 7 mei
Wrap-Up sprint 10 Laatste dingen afmaken, sprint review voorbereiden

### Vrijdag 9 mei
Retrospect sprint 10 terugkijken op de afgelopen sprint. Reflecteren op Methodisch handelen, Communiceren. Probleemoplossend vermogen

--------------

## Sprint 11 (Pleasurable UI)

### Maandag 12 mei (Week 1)
Ik heb een sprintplanning gehad over Pleasurable UI met uitleg over de leertaak en de werkwijze, samenwerken, taken plannen en MoSCoW bepalen, en met je team aan de slag met de Feature branch Workflow. Dit houdt kortgezegd in dat ik ga leren hoe je makkelijker en gestructureerder kan samenwerken in code. 

### Dinsdag 13 mei 
Css Weekly gelezen en gekeken naar de code van '[Curved Box Cutouts](https://frontendmasters.com/blog/curved-box-cutouts-in-css/?utm_source=CSS-Weekly&utm_medium=newsletter&utm_campaign=issue-611-may-1-2025&_bhlid=fa3465333dded105c069197cbf21c3645fa94068)'. Ik heb de code overgenomen in mijn i-love-web code en ik ben bezig om hier in mijn website iets leuks mee te doen.

### Woensdag 14 mei 
Workshop Feature Branches & Pull Requests gevolgd over hoe je met een team kan samenwerken op een code base met behulp van Feature Branches en Pull Requests. Vandaag hebben we de bugs gefixt met betrekking tot het pullen en pushen van code. Blijkbaar is het namelijk de bedoeling dat je telkens nieuwe branches maakt en daarom kon ik de code van mijn groepsgenoten niet zien. 

### Donderdag 15 mei
Ik heb doorgewerkt aan de website. Ik vond toevallig in mijn [mailbox](https://leanrada.com/notes/css-only-lqip/?utm_source=CSS-Weekly&utm_medium=newsletter&utm_campaign=issue-610-april-24-2025&_bhlid=1ce64b11788d6b29b396e68e2879990f63b931eb) iets over css image blurry placeholders. Ik wil hier in mijn project mee gaan werken als onderdeel van het skelet layout wat we moeten implementeren.

### Vrijdag 16 mei
Ik heb een Code/Design-review gedaan op de gezamenlijke website en ik heb samen met mijn groepje met Koop en Charley een gesprek gehad over hoe we het beste taken kunnen structureren in issues. Dit blijft altijd een beetje tricky, omdat je het goed wil doen volgens de juiste methode, maar je wil ook graag werken op een manier dat voor jou werkt. Daarom hebben we ervoor gekozen om het projectboard toch op de default wijze te gebruiken. Koop zei dat deze templates al goed genoeg zouden moeten werken. Bovendien kan je in een projectboard via andere 'views' veel duidelijker zien wat je nog moet doen.

------------------

### Maandag 19 mei (Week 2)
Op deze dag stond een workshop over de pleasurable laag op het programma. Specifiek over het ontwerpen en bouwen van een van interactie met deze laag. We hebben in Figma schetsen gemaakt en we hebben deze ook laten animeren zonder de schets al te bouwen. 

### Dinsdag 20 mei
Vandaag heb ik doorgewerkt aan het schetsen van mijn interactie en ik heb ook nagedacht over hoe ik de interactie ga maken. 

### Woensdag 21 mei
Vandaag heb ik een workshop gevolgd over Client-Side scripting voor UX met verschillende technieken die je kan gebruiken om de interface pleasurable te maken. We hebben prototypes van elkaar bekeken en we hebben een aparte feature branch gemaakt in de gezamenlijke repo om de interactie vervolgens te kunnen bouwen.

### Donderdag 22 mei
Verder gewerkt aan de website en aan de interactie. 

### Vrijdag 23 mei
We hebben een standup gehouden en afgesproken dat maandag alle feature branches af zijn zodat we aan de hand van pull-requests alles tot een website kunnen samenvoegen.

---------------

### Maandag 26 mei
Vandaag zijn we met het samenwerkingsgroepje weer begonnen met een standup. We hebben pull-requests samengevoegd en we hebben overlegd over de vervolgstappen. Er kwamen wel problemen naar boven omdat sommige dingen niet goed mergden... Daar hebben we nog even de tijd voor.

### Dinsdag 27 mei
Vandaag hebben we zoveel mogelijk bugs geprobeerd op te lossen. We willen zoveel mogelijk kunnen laten zien ook met betrekking tot functionaliteit. We hebben de Readme geschreven om ons voor te bereiden op de sprint review.

### Woensdag 28 mei
Vandaag hadden we de sprint review. We hebben de Readme gepresenteerd aan de opdrachtgever en we hebben uitgelegd wat we hebben gemaakt.

-------------

### Maandag 2 juni
Vandaag stond een sprintplanning op het programma. We hebben besproken wat ons deze sprint te wachten staat. Na de sprint planning kregen we uitgelegd dat we een nieuwe opdrachtgever zouden krijgen en dat we daar in de middag gelijk heen zouden moeten gaan.

### Woensdag 4 juni
Ik heb mijn planning besproken met een leraar (Koop) en ik heb gekeken of ik bijvoorbeeld mijn issues en projectboard goed had georganiseerd. 

### Vrijdag 6 juni
Ik heb verder gewerkt aan mijn website. Ik ben bezig met paginering begrijpen.

-----------

### Woensdag 11 juni 
Workshop over gebruikerservaring. Het is belangrijk dat elke gebruiker goed op mijn website kan navigeren.

### Maandag 16 juni
Ik heb vandaag mijn code gerefactord. Ik heb ervoor gezorgd dat mijn html en css netjes en begrijpelijk is.

### Woensdag 18 juni
Ik heb mij voorbereid op de sprint review. Ik heb de laatste dingen opgelost mbt code.

### Vrijdag 20 juni
Retrospect gehad. Begonnen met dingen klaarzetten om in te leveren in Portflow.









