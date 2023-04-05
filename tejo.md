# Fetch Api

## Intro
Er was een probleem in de site dat als er iemand iets toevoegt aan zijn/haar favorieten, de pagina blijft herladen.
![Foto van een browser die blijft laden](https://user-images.githubusercontent.com/90248566/230065008-317be21e-23c2-43a5-bb55-cf27497268b7.jpg)

## Wat is Fetch Api
Doormiddel van een fetch api kan je http request doorsturen naar de server. Fetch is eigenlijk een makkelijkere te gebruiken versie van XMLHttpRequest. Omdat het gebruikt maakt van promisses. Doormiddel van een fetch api kan je een request versturen en een response lezen.

## Fetch api van toepassing.
Dit is de code in ejs waarin ik een input een class, id naam, type en value meegeef.
```
					<input
					class="likeButton"
						id="<%= data[i]._id %>"
						name="Like"
						type="submit"
						value="<%= data[i]._id %>"
					/>
```
Als eerste heb ik alle like buttons dezelfde class gegeven zodat die allemaal gevonden kunnen worden door een querySelectorALL.
`const form = document.querySelectorAll('.likeButton')`.
Hierna kan een async functie gemaakt worden met daarin een prefentdefault die ervoor zorgt dat de pagina niet refresht. 
```
	event.preventDefault() 
```
Vervolgens kan er een const worden aangemaakt waarin je een string maakt met de value waarna je een object maakt met de property new like en de value van de like button.
```
	 const { value } = event.currentTarget 
	 const likeValue = { newLike: value } 
```
Het volgende stap is om de value te versturen doormiddel van een fetch hierin maak je onder andere gebruik van een post request. Ook wil je het versturen als een json dus dat wordt gedaan door een json.stringfy. Tot slot wil je dat de variable van de response returned wordt.
```
	const response = await fetch(`/favorites${value}`,
	 { method: 'POST', headers: {
		 'Content-Type': 'application/json' 
		},
		body: JSON.stringify(likeValue) }) 
		return response
	};
```
Tot slot wil je dat de functie in werking wordt gezet doormiddel van een addeventlistener met een click event.
```
form.forEach(button => button.addEventListener('click', likeHandler));
```
## Bronnen
* [Developer Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
* [Javascriptutorial](https://www.javascripttutorial.net/javascript-fetch-api/)

