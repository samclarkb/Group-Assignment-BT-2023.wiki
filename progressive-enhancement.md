# Progressive Enhancement

Voor progressive enhancement hebben wij vooral gekeken naar de basis functies binnen onze app. Namelijk het toevoegen van albums aan de app.
Deze feature is nog steeds werkend, ook als javascript om de een of andere reden niet werkt of uit staat binnen de gebruikte browser. <br>
Ook is het mogelijk om albums te liken en dit dan ook goed op te slaan in de database zonder enige extra stappen die nodig zijn. <br>
Helaas is het niet mogelijk geworden om de Spotify Embed Frame te laden wanneer JS uit staat/niet werkt. Hier is namelijk wel client-side JS voor nodig aangezien de OEmbed van Spotify werkt dmv dynamisch de URL's ophalen en van die URL data te maken die vervolgens op de pagina weergegeven kan worden.
