Tijdens het groepsproject heb ik mij vooral bezig gehouden met de like functie. Ik heb deze functionaliteit moeten herschrijven, omdat we inloggen/registreren aan de app hebben toegevoegd. In het vorige prototype beschikte ieder album over de 'like' property en deze had een boolean als value. Wanneer de value _true_ was werd het album getoond op de favorieten pagina. Vanwege het toevoegen van gebruikers was deze opzet niet meer mogelijk en moest ik een andere manier verzinnen het liken te realiseren.

In plaats van een like property in ieder album object, heb ik ervoor gekozen om iedere gebruiker te voorzien van een like property met een array als value. Alle albums die in deze array worden gestopt worden getoond op de favorieten pagina. Ik heb een form gemaakt met een post action naar de favorites:id route. Wanneer er op de button wordt geklikt wordt het id van het betreffende album verzonden naar de favorites:id route. 

```js
<form class="likeForm" action="favorites<%= data[i]._id %>" method="POST">
 <label for="<%= data[i]._id %>">
 <% if(user.includes(data[i].Title)){ %>
 <i onclick="toggle(this)" class="fa fa-heart"></i>
 <% } else{ %>
 <i onclick="toggle(this)" class="fa fa-heart-o"></i>
 <% } %>
 </label>
 <input class="likeButton" id="<%= data[i]._id %>" name="Like" type="submit" value="<%= data[i]._id %>" />
</form>

```

De onderstaande functie zorgt voor het uiterlijk van de like button en staat in de script.js. De _fa-heart_ en de _fa-heart-o_ zijn beide Fontawesome classes die beide een ander uiterlijk hebben.

```js
const toggle = heart => {
 if (heart.classList.contains('fa-heart')) {
  heart.classList.remove('fa-heart')
  heart.classList.add('fa-heart-o')
} else {
  heart.classList.remove('fa-heart-o')
  heart.classList.add('fa-heart')
 }
}
```

_currentUser_ verwijst naar het object van de huidige gebruiker waar de _like_ array onderdeel van is. _currentAlbum_ verwijst naar het album van het POST request en _albumTitle_ is de array met alle favorieten albums van de gebruiker.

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