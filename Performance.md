# Performance 
Waar we als team nog eens goed naar moeten kijken is performance. Onze site is niet zodanig groot dat we hier veel rekening mee hebben hoeven houden, maar eventueel in de toekomst zou dit zeker nodig zijn. Performance draait eigenlijk om hoe snel de content van je website laadt. Om een duidelijk beeld te krijgen van hoe je dit het beste kunt doen hebben we hier onderzoek naar gedaan.

## Code Minification?
Wat is Code Minification? Het woord zegt het eigenlijk al het verkleinen van code. Het gaat hier om het optimaliseren van code om de snelheid van de website te verbeteren. Het grootste probleem is dat het de functionaliteit kan verslechteren. Het minimaliseren van code kan voor vrijwel alle programmeertalen. Alle witruimte, spaties en enters worden zo goed als verwijderd, waardoor het vrijwel onleesbaar wordt. Het lastig is dat je nu moet gaan kijken of alles nog werkt zoals het zou moeten werken. 

## Lazy Loading
Lazy Loading houdt in dat bepaalde elementen langzaam worden geladen zodat hetgeen dat op dat moment nodig is sneller kan worden geladen. Denk aan afbeeldingen die buiten beeld zijn. Die hoeven pas echt te worden laten zien als de gebruiker daar naar toe scrollt. Er zijn verschillende libraries die hiermee kunnen helpen. Zo heb je blazy.js, die goed is in het lazy loaden van afbeeldingen, iframes, video en andere bronnen, LazyLoad, die met een script automatisch afbeeldingen laadt wanneer deze binnen het beeld verschijnen en nog veel meer. Allemaal meer het doel om de performance te verbeteren.

## GZIP
GZIP lijkt een beetje op een ZIP bestand, maar dan voor webpagina's. GZIP wordt gebruikt om webpagina's te comprimeren en daarmee snel te kunnen versturen over het internet. GZIP kan de hoeveelheid data met wel 70% verminderen. Dat maakt je bestand om te versturen dus veel kleiner. Er zijn methodes die nog veel beter kunnen comprimeren, maar die zijn niet sneller dan GZIP, daarom wordt dit vaak gebruikt als de standaard. 

## Render Blocking
Render blocking resources zijn de statische bestanden zoals HTML, CSS en Javascript bestanden die noodzakelijk zijn om een pagina te laten zien. Dit worden render blocking resources genoemd omdat door deze bestanden het downloaden en renderen van de rest van de bestanden pauzeert. Deze render blocking resources zijn soms niet eens nodig voor de basis van de pagina en het kost dus soms onnodig tijd om deze als eerste te renderen. Je kunt je dus voorstellen dat als de pagina niet al deze resources hoeft te renderen de pagina sneller klaar is om gezien te laten worden. Bestanden die dit kunnen veroorzaken zijn de CSS stylesheet, Javascript bestanden in de <head> tag en fonts die via een lokale server worden ingeladen. Er zijn een aantal manieren om dit sneller te maken:
- Voeg geen CSS toe met @import
- Gebruik de media attribute voor conditionele stijl
- Stel niet-kritieke CSS uit (Dit kan door middel van een extra css bestand onder in je html)
- zet je script tag niet in de <head> maar onderin je body
- Zoek en verwijder ongebruikte CSS en JavaScript
- Splits code op in kleinere bundels
- Verklein CSS en JavaScript
- Laad custom fonts locally (gebruikt @font-face en gebruik font-display met de swap-waarde)

## HTTP Caching
HTTP Caching houdt in dat het device van de gebruiker een kopie van bepaalde gegevens tijdelijk kan opslaan wanneer de gebruiker iets opvraagt. Dit gebeurt zodat wanneer de gebruiker later het zelfde opvraagt het device eerst gaat kijken of er een bruikbare cache is, zodat die deze niet opnieuw hoeft op te vragen bij de server want dat duurt langer. Daarbij heb je private cache (gegevens die specifieke voor een gebruiker zijn en lokaal worden opgeslagen) en shared cache (gegevens die gedeeld kunnen worden tussen gebruikers en dus niet lokaal worden opgeslagen). Het fijne hiervan is dat het de snelheid van de webpagina bevorderd. 