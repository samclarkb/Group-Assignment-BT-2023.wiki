# Fetch Api

## Intro
Er was een probleem dat als iemand iets toevoegt aan zijn/haar favorieten de pagina blijft herladen.
![Foto van een browser die blijft laden](https://user-images.githubusercontent.com/90248566/230065008-317be21e-23c2-43a5-bb55-cf27497268b7.jpg)

## Wat is Fetch Api
Doormiddel van een fetch api kan je http request sturen naar de server. Fetch is eigenlijker een makkelijkere te gebruiken van de XMLHttpRequest. Omdat het gebruikt maakt van promises. Een fetch doormiddel van een fetch api kan je een request versturen en een response lezen.

## Fetch api van toepassing.
Dit is de code in ejs waarin een input een class, naam, type en value meekrijgt.
```
					<input
					class="likeButton"
						id="<%= data[i]._id %>"
						name="Like"
						type="submit"
						value="<%= data[i]._id %>"
					/>
```
Als eerste moet je alle like buttons dezelfde class geven zodat die gevonden kunnen worden door een queryselector all.
`const form = document.querySelectorAll('.likeButton')`.
Hierna maakt de gebruiker een async functie waarin er gebruik wordt gemaakt van een prefentdefault wat ervoor zorgt dat de pagina niet refresht. 

