# Stephan - Spotify API/Embed Code

Wij wilden een manier vinden om de albums te delen met anderen zonder dt het te veel nieuwe of moeilijke stappen introduceerde.
Hiervoor ging ik kijken naar de Spotify API en of die goed was te implementeren binnen onze app. Ik kwam er al snel achter dat deze API wat ingewikkeld was om werkend te krijgen voor de tijd die wij hadden. Wel was ik tijdens onderzoek naar de API een andere manier gevonden, namelijk de Embed Code van Spotify sharing zelf. Om een dynamische Embed frame te krijgen kan je via Spotify de OEmbed dat implementeren. Hier ben ik mee aan de slag gegaan en heb ik het volgende gedaan om het aan de praat te krijgen.

## Setup

```javascript
    const frame = document.getElementById('embed-frame')
    const spotifyUrl = document.getElementById('spotifyUrl').value

    const changeSong = async url => {
	fetch(`https://open.spotify.com/oembed?url=${url}`)
	    .then(response => response.json())
	    .then(data => {
	        frame.innerHTML = data.html
    })
    }
    changeSong(spotifyUrl)
```

De bovenstaande code is de setup voor het frame. Hier wordt dat element en de aangegeven Spotify URL eerst uit de pagina gehaald. <br>
Vervolgens wordt de URL toegevoegd aan de OEmbed van Spotify en wordt hier data opgevraagd dmv Fetch. Uit deze data wordt de Embed code in de html van het opgehaald frame element gezet.

    <div class="formText">
	    <label for="SpotifyLink"><h2>Spotify Link:</h2></label>
	    <input id="SpotifyLink" type="text" name="SpotifyLink" pattern="https?://open.spotify.+" required></textarea>
    </div>

Dit stukje code is onderdeel van de "Add Album" Form en deze specifieke input field is voor de Spotify URL. Om zeker te zijn dat er een Spotify URL wordt toegevoegd is er een pattern bij gezet waar aangegeven wordt dat `https://open.spotify.` aanwezig moet zijn in de url zelf.

    <div id="embed-frame"></div>
    <input type="hidden" id="spotifyUrl" value="<%= SpotifyLink %>">

Deze twee elementen staan op de detail pagina en worden dus opgevraagd in de JS om vervolgens de `embed-frame div` om te bouwen naar de Spotify Embed frame.

## Functies
Als eerste heeft dit de functie om het album als Spotify Embed te tonen onder de description aangegeven door de persoon die het album toegevoegd heeft. Daarnaast kan je daardoor het album heel makkelijk delen door de "Share" knop te gebruiken binnen het Embed frame.

Als extra functie hadden wij kort de mogelijkheid dmv de Embed code de Titel en Cover art van het album of track automatisch te laden zonder dat deze handmatig toegevoegd hoeft te worden. Dit hebben wij uiteindelijk weggelaten omdat dit te veel weg haalt van de handelingen van de gebruiker.

## Resultaat
Hieronder wordt het resultaat van de setup getoont zoals hij in de app te zien zal zijn.
<img width="398" alt="Screenshot 2023-04-05 at 13 28 04" src="https://user-images.githubusercontent.com/34220602/230067464-1e31d7ba-f4b1-4f01-b3d9-e29fa3f15052.png">
