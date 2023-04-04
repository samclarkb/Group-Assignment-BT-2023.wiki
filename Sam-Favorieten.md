Tijdens het groepsproject heb ik mij vooral bezig gehouden met de like functie. Ik heb deze functionaliteit moeten herschrijven, omdat we inloggen/registreren aan de app hebben toegevoegd. In het vorige prototype beschikte ieder album over de 'like' property en deze had een boolean als value. Wanneer de value _true_ was werd het album getoond op de favorieten pagina. Vanwege het toevoegen van gebruikers was deze opzet niet meer mogelijk en moest ik een andere manier verzinnen het liken te realiseren.

In plaats van een like property in ieder album object, heb ik ervoor gekozen om iedere gebruiker te voorzien van een like property met een array als value. Alle albums die in deze array worden gestopt worden getoond op de favorieten pagina. _currentUser_ verwijst naar het object van de huidige gebruiker waar de _like_ array onderdeel van is. _currentAlbum_ verwijst naar het album van het POST request en _albumTitle_ is de array met alle favorieten albums van de gebruiker.

```js
const currentUser = await Users.findOne({ _id: req.session.user.userID })
const currentAlbum = await Albums.findOne({ _id: req.params.id })
const albumTitle = currentUser.Like.map(item => item.Title)
```

Ik heb een if else statement geschreven om te check of het betreffende album in de array staat of niet. Dus wanneer de album titel overeenkomt met een titel uit de array, wordt het album door middel van de _pull_ methode uit de array gehaald. De _findOneAndUpdate_ en _pull_ methodes zijn beide functies van mongoose. Op het moment wanneer de titel niet overeenkomt met een titel uit de array, wordt het album in de array gestopt.

```js
if (albumTitle.includes(currentAlbum.Title)) {
			const updateFavorite = await Users.findOneAndUpdate(
				{ _id: currentUser.id },
				{ $pull: { Like: currentAlbum } }
			)
		} else {
			const updateFavorite = await Users.findOneAndUpdate(
				{ _id: currentUser.id },
				{ $push: { Like: currentAlbum } }
			)
		}

``` 