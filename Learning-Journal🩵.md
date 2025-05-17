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
Vandaag hadden we weer een expo voorbereid waarin we de [gezamenlijke website](https://connect-your-tribe-team-squad-page-0i5a.onrender.com/) hebben getoond. We hadden daarnaast nog een retrospect waarbij we terugkijken op sprint 7. We hebben bewijslast verzameld voor Samenwerken, Probleemoplossend vermogen en Lerend vermogen.

----------------

## Sprint 8 (Server Side Rendering)

### Maandag 3 maart
Sprintplanning gehad over Server-Side Rendering met uitleg over de leertaak en de werkwijze. Deze sprint is erg kort en is vooral gericht op het correct ophalen van data. Wat heb ik gedaan?
- Opdrachtgever gekozen: Bieb in Bloei
- Briefing voorbereid en vervolgens de [debriefing](https://github.com/saschavanvliet/server-side-rendering-server-side-website?tab=readme-ov-file#debriefing-opdrachtgever) gemaakt en opgestuurd naar de opdrachtgever.
- Schetsen gemaakt 

### Woensdag 5 maart
Data gefetcht uit Directus met JSON-data van Bieb in Bloei. Workshop gevolgd over het fetchen van data en hoe je dit kan gebruiken in Liquid om HTML te renderen.

### Vrijdag 7 maart
Ik heb een Code/Design-review gedaan om te testen of de [website](https://server-side-rendering-server-side-website-dkla.onrender.com/) enigzins oke is. Mijn website is niet visueel heel goed gestyled nog, maar ik heb wel de juiste kleuren geimplementeerd in een stylesheet dat tot stand is gekomen uit een bestaande styleguide.

----------------

### Maandag 10 maart
Workshop gevolgd over Routing, Request en Response over URL design, Routes en Request parameters gebruiken om data te laden.

### Woensdag 12 maart
Workshop gevolgd data mapping over het bewerken van een JSON object in Liquid met `map`, `append`, `replace` en meer.

### Vrijdag 14 maart
Vandaag hebben we een retrospect gedaan waarbij we terugkijken op sprint 8. Ik heb in Portflow gereflecteerd op Methodisch handelen, Communiceren en Probleemoplossend vermogen

-----------

## Sprint 9 (The Web is For Everyone)

### Maandag 17 maart
Sprintplanning over The Web is for Everyone met uitleg over deze sprint, de leertaak en de werkwijze,

### Woensdag 19 maart
Workshop UI states over het onwerpen en bouwen van UI states zodat een gebruiker goede feedback krijgt

### Vrijdag 21 maart
Code/Design-review test de UI states voor het posten en bewaren van data op de server






