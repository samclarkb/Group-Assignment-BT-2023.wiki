Tijdens het groepsproject heb ik mij vooral bezig gehouden met de like functie. Ik heb deze functionaliteit moeten herschrijven, omdat we inloggen/registreren aan de app hebben toegevoegd. In het vorige prototype beschikte ieder album over de 'like' property en deze had een boolean als value. Wanneer de value _true_ was werd het album getoond op de favorieten pagina. Vanwege het toevoegen van gebruikers was deze opzet niet meer mogelijk en moest ik een andere manier verzinnen het liken te realiseren.

In plaats van een like property in ieder album object, heb ik ervoor gekozen om iedere gebruiker te voorzien van een like property met een array als value. Alle albums die in deze array worden gestopt worden getoond op de favorieten pagina.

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