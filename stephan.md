# Stephan - Spotify API/Embed Code

Wij wilden een manier vinden om de albums te delen met anderen zonder dt het te veel nieuwe of moeilijke stappen introduceerde.
Hiervoor ging ik kijken naar de Spotify API en of die goed was te implementeren binnen onze app. Ik kwam er al snel achter dat deze API wat ingewikkeld was om werkend te krijgen voor de tijd die wij hadden. Wel was ik tijdens onderzoek naar de API een andere manier gevonden, namelijk de Embed Code van Spotify sharing zelf. Om een dynamische Embed frame te krijgen kan je via Spotify de OEmbed dat implementeren. Hier ben ik mee aan de slag gegaan en heb ik het volgende gedaan om het aan de praat te krijgen.

# Setup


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
