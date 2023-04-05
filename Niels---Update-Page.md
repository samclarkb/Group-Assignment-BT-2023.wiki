# Update Profile
Ik heb de afgelopen weken gewerkt aan het updaten van het profiel van de user.

<img width="207" alt="Scherm­afbeelding 2023-04-05 om 12 11 16" src="https://user-images.githubusercontent.com/112495196/230051156-967dbf36-acc5-41c9-bfba-22860b4bebc2.png">
<img width="210" alt="Scherm­afbeelding 2023-04-05 om 12 11 42" src="https://user-images.githubusercontent.com/112495196/230051148-962c26e3-307e-471a-b35b-4c4662459d6a.png">

## Styling
De styling heb ik grotendeels overgenomen van de rest van de matching-app ik heb de pagina een class gegeven zodat ik bepaalde dingen handmatig nog kon stylen zonder de hele app aan te passen. 

```css
.update {
	margin-bottom: 2em;
}

.update fieldset {
	margin: 1em;
	margin-bottom: 3em;
}

.update h3 {
	font-size: 1.5em;
	margin: 0;
}

.update h4 {
	margin: 0;
}

.update input[type='password'] {
	margin-bottom: 1em;
}

.update input[type='submit'] {
	margin: 0;
}

.update figure {
	width: 13em;
	height: 13em;
	margin-bottom: 1em;
	clip-path: circle();
}

.update figure img {
	height: 100%;
	width: 100%;
	object-fit: cover;
}

.update .passError {
	color: red;
	font-weight: 700;
	margin: 0;
}
```

## .get request
Om mijn pagina te laten zien had ik een aantal gegevens nodig uit de database. Ik wilde namelijk op de pagina laten hoe het profiel van de gebruiker er uit ziet. Hiervoor moest ik een .get request maken en deze gegevens uit de database halen. Hieronder zie je hoe ik de user uit de database slechtere en deze vervolgens render naar de /update pagina. Ook geef ik een state mee die later nodig is om te kunnen zeggen of het wachtwoord klopt.

```javascript
.get('/update', authorizeUser, async (req, res) => {
	const fetchOneUser = await Users.find({ _id: req.session.user.userID })
	const currentUser = await Users.find({ _id: fetchOneUser[0]._id })
	res.render('update', { data: currentUser, passError: 'false' })
})
```

## Update EJS
De gegevens die ik uit de database haal moeten natuurlijk getoond worden aan de gebruiker. Dit doen we door een EJS template te gebruiken.
Doordat we net deze data hebben opgehaald kunnen we het nu aan de clientside laten zien. Hieronder zie je hoe ik dat gedaan heb. We laten alles zien behalve het wachtwoord. 

Het ophalen van de profielfoto:
```html
<img src="/images/<%= data[0].Profilepic.data %>" alt="profilePic" />
```

Het ophalen van de username:
```html
<h4><%= data[0].Username %></h4>
```

Het ophalen van het email-adres
```html
<h4><%= data[0].Email %></h4>
```

## .Post Request
Het moeilijkste gedeelte ligt hem bij de post request. Hierbij moet data gevonden worden en ook geüpdate met nieuwe data. Dat was niet altijd even makkelijk, omdat overal verschillende conditions aanhingen. Bij de invulvelden mocht namelijk niks leeg zijn, anders veranderde je je gegevens naar niks. Ook bij het wachtwoord zit een condition dat je je oude wachtwoord eerst moet invullen wil je hem aan kunnen passen. Als dit niet overeenkomt met het huidige wachtwoord, moet de gebruiker een error krijgen. Daarover later meer. We beginnen bij het begin. Wanneer de gebruiker op 'save changes' klikt start de post request. Het eerste wat we dan gaan doen is proberen om de gebruiker te vinden:

```javascript
.post('/update', upload.single('profilePicture'), async (req, res) => {
		try {
			//fetch user
			const fetchOneUser = await Users.find({ _id: req.session.user.userID })
			const currentUser = await Users.find({ _id: fetchOneUser[0]._id })
```

### Profile Picture Updaten
Boven aan de pagina kun je als eerste je profielfoto updaten. Dit kan met het input type: 'file'. Hiervoor moet ook in het formulier: ``` enctype="multipart/form-data" ``` staan. 

```html
<input id="profilePicture" type="File" name="profilePicture" />
```

Vervolgens moeten we in Javascript een aantal conditions geven aan het uploaden van een file. Als hij leeg is moet hij bijvoorbeeld niks doen en wanneer er wel een plaatje in staat moet hij die updaten. Dat doen we als volgt:

```javascript
//if profile picture is empty keep current profile picture
if (req.file == undefined) {
	var newProfilePic = {
		$set: {
			Profilepic: {
				data: currentUser[0].Profilepic.data,
				contentType: 'image/png',
			},
		},
	}
	console.log('there is no file uploaded')
}
//if input is not empty replace with new profile picture
if (req.file != undefined) {
	newProfilePic = {
		$set: { Profilepic: { data: req.file.filename, contentType: 'image/png' } },
	}
	console.log('there is a file uploaded')
}
```  

### Username en Email Updaten
Het updaten van de username en email gaan precies het zelfde als het updaten van de profielfoto. Het enige verschil is dat het input type van een username en email allebei een string zijn en van een profielfoto is het een file. Wel kunnen we in de front-end aangeven wat voor type strings het zijn. Bij email is het bijvoorbeeld handig om te weten dat het een email is en voor de username gewoon tekst:

```html
<!-- change username -->
<fieldset>
	<legend><h3>Change Username</h3></legend>
	<h4><%= data[0].Username %></h4>
	<div class="formText">
		<label for="newUsername"><h4>New Username:</h4></label>
		<input id="newUsername" type="text" name="newUsername" />
	</div>
</fieldset>
<!-- change email -->
<fieldset>
	<legend><h3>Change Email</h3></legend>
	<h4><%= data[0].Email %></h4>
	<div class="formText">
		<label for="newEmail"><h4>New Email:</h4></label>
		<input id="newEmail" type="email" name="newEmail" />
	</div>
</fieldset>
```

In Javascript moeten we weer een aantal conditions aangeven. Bij een string is dat wat makkelijker. Ik zeg alleen, als de input leeg is behoudt dan de oude gegevens en zo niet update deze dan met de nieuwe gegevens:

```JavaScript
//if username is empty keep current username
if (req.body.newUsername == '') {
	newUsername = currentUser[0].Username
	console.log('there is no new username')
}

//if email is empty keep current email
if (req.body.newEmail == '') {
	newEmail = currentUser[0].Email
	console.log('there is no new email')
}
```

### Wachtwoord Updaten
Het updaten van het wachtwoord is het lastigst van allemaal. Wanneer de gebruiker een account aanmaakt wordt het wachtwoord door middel van bcrypt vertaald naar een vrijwel onleesbaar stuk tekst. Dit om te voorkomen dat bij een datalek de wachtwoorden van de gebruikers zijn te achterhalen. Eerst moet er dus een functie komen die het ingevoerde wachtwoord vertaalt met bcrypt en daarna gaat controleren of die overeenkomt met het vertaalde wachtwoord in de database:

```javascript
//current password equals current password in database in hash
const hashCheck = await bcrypt.compare(
	req.body.currentPassword,
	currentUser[0].Password
)
```

Daarna moet er een condition komen die zegt wat er moet gebeuren als er iets niet klopt. In dit geval zeggen we dat als het wachtwoord niet klopt of het veld van het oude wachtwoord leeg is dat de functie moet worden afgebroken en moet worden gerefresht met de originele data EN een errorState moet meegeven. Ook als het wachtwoord wel goed is ingevoerd maar je laat het volgende veld leeg zal er een error worden weergegeven.

```javascript
//if password not empty and current password is not the same as current password in database give error
if (
	(req.body.currentPassword !== '' && hashCheck === false) ||
	(req.body.currentPassword == '' && req.body.newPassword !== '')
) {
	return res.render('update', { data: currentUser, passError: true })
}
else if (
	hashCheck === true && req.body.newPassword == ''
	) {
	return res.render('update', { data: currentUser, passError: true })
}
```

Omdat we vanuit Javascript zeggen dat passError: true is, zal de pagina een paragraaf een maken met de tekst incorrect password:

```html]
<% if (passError === true) { %>
	<p class="passError">Incorrect password or empty new password</p>
<% } %>
```

## Versturen 
Nadat alles is gecontroleerd moet het in variabelen gestopt worden en verzonden worden naar de database. Als alles is goed gegaan zal de gebruiker worden doorgestuurd naar een succes pagina:

```javascript
var newUsername = { $set: { Username: req.body.newUsername } }
var newEmail = { $set: { Email: req.body.newEmail } }
var newPassword = { $set: { Password: hashedPwd } }
var newProfilePic = { $set: { Profilepic: { data: req.file.filename, contentType: 'image/png' }}}

//update user
await Users.findOneAndUpdate({ _id: currentUser[0]._id }, newProfilePic)
await Users.findOneAndUpdate({ _id: currentUser[0]._id }, newUsername)
await Users.findOneAndUpdate({ _id: currentUser[0]._id }, newEmail)
await Users.findOneAndUpdate({ _id: currentUser[0]._id }, newPassword)

res.redirect('/succesUpdate')
```


