Hier zie je alle We Love Webs die ik heb gevolgd gedurende de hele opleiding. 


Lezing pre css day events

# Begin lezing
Sanne liet een paar projecten zien van studenten en van zichzelf die gemaakt waren aan de hand  van css. Deze projecten zagen er erg ingewikkeld uit. Tevens legde hij iets uit over de indeling van de minor die je zou kunnen volgen aan de opleiding.

# Bramus van Damme
Allereerst liet hij een paar werken zien die gemaakt waren aan de hand van view transitions. Je kan dit in verschillende browsers gebruiken, maar er moeten nog wel dingen getweeked worden. “The View Transition API gives you the power to create seamless transitions between 2 different views of your website”. 
```
Document.addEvenntListener(‘click’, e  {
```
There will be a cross overlap between old en new content. 
```
Document.startViewTransition( ()  {                                   
     nextSentence ()
});
```
``` css
: root : : view-transition
      : : view-transition-group (root)
                   : : view-transition-image-pair (root)
                          : : view-transition-old (root)
                          : : view-transition-new (root)
```
2 Snapshots over elkaar.
We kunnen de animatie naam veranderen en we kunnen de keyframes veranderen. 
Live transitions. Fade in, fade out.
The group is the one responsible for changing everything. For example size.

1.	Identify a name  bijv card, cover, control
2.	Trigger view transition
3.	Customize animations using css
Nieuwe dingen ; het is nu beschikbaar in chrome. 
Een ding wat niet fijn is is dat je nu nog zelf voor alles namen moet geven per view-transition. 
Events on old page:
-	Navigate
-	Pagehide
-	Visibilitychange
-	Unload
-	Pageswap 

Events on the new page
-	Load 
-	Pageshow 
-	Pagereveal

# Miriam Suzanne
Normal flow is de default layout van het web. 
Intrinsic sizing
Extrinsic sizing

Content pushing out and pushing in. You cant change the container your quering. For size related queries you have to turn off intrinsic sizing, which won’t always go well. 
Contain : style ; 
Height : inline size ;
Containment is invasive. There are too many side effects. 
You can measure actual styles with container queries.


Jaar 2
# Vasilis van Gemert - 13-09-2024
- Was kunstenaar
- Code kost niks dus makkelijk te gebruiken

Flexbox, animaties. Is er een nieuwe css techniek? Dan kijk ik of ik dat bijvoorbeeld in mijn homepage kan gebruiken.

Zijn favoriete website: https://lovenonsense.com
--> Zelf gemaakt; liefde voor onzinnige dingen.
Hij heeft meerdere poppetjes gemaakt met bepaalde functies. Met de letter L kan je bijvoorbeeld een laser tevoorschijn laten komen in het ontwerp.

Ook liet hij een voorbeeld zien met schilderijen. Hij had namelijk een toffe animatie gemaakt waarbij er een flip tevoorschijn kwam met de achterkant van het schilderij.

Een ander voorbeeld was een voorbeeld met klokken. Hij vertelde een grappig verhaal over dat er in Griekenland minder strict wordt gedaan over de tijd. Hij had ook andere klokken gemaakt met een ander soort tijd grootheid.

Tip: maak je websites minder saai! Gebruik de leuke animaties en poppetjes etcetera, want dan wordt je site leuker om op te navigeren.

Een ander voorbeeld: hij ontwikkelde een eigen lettertype met een variabel font. Als je typt lijkt het alsof het op een typemachine is gemaakt. Dit heeft hij gedaan door alle knoppen die aan de buitenkant zitten minder dik te maken.

Toegankelijkheid: Voorbeeld lift. Het liftje voor iemand in een rolstoel gaat super langzaam. Als er meerdere mensen tegelijkertijd ergens moeten zijn om een bepaalde tijd is dit helemaal niet mogelijk.

Ander voorbeeld met website: Het kan 2 minuten duren voordat je als blinde iets kan vinden. 
Geluidinzicht.nl

^^ Redenen waarom hij het web zo mooi vindt.