# Inloggen
Bij dit teamproject heb ik me voornamelijk gefocust op de feature inloggen. 
Ik ben bij dit project een stap verder gegaan met het inloggen. Ik heb gebruik gemaakt van de volgende functionaliteiten: Sessions en authorization.

Wanneer een gebruiker is ingelogd, moet de client en de server onthouden wie er is ingelogd en de gegevens van deze gebruiker uit de database kunnen gebruiken. Ook wanneer de gebruiker een andere pagina binnen we website bezoekt. Om dit te doen is er wat research nodig. Er zijn een aantal manieren om dit te bereiken.

## Cookies vs sessions vs tokens
### Tokens 
De eerste manier is door gebruik te maken van een token. Tokens hebben een voordeel dat een gebruiker in een third-party app kan inloggen met de gegevens van een andere website zodat die de gegevens kan gebruiken die de third-party app nodig heeft. Een voorbeeld hiervan is een app dat jouw uitgaven bijhoud waarbij er ingelogd moet worden via je bank. De gegevens/informatie van de gebruiker staat opgeslagen in de token zelf.

### Cookies 
Cookies is een manier om de data van de gebruiker mee te gegeven na elk request dat een client maakt. Na elk request word de cookie meegenomen waarna de server deze kan uitlezen. Cookies worden opgeslagen in de client. Een groot nadeel van cookies is security. Data in een cookie kan worden uitgelezen in een browser. Daardoor is het belangrijk om geen gevoelige gegevens van de gebruiker mee te geven in een cookie.

### Sessions
Sessions maken gebruik van session id’s. Deze zijn uniek aan de gebruiker die is ingelogd. De session id word doormiddel van een cookie verstuurd tussen client en browser. Data van de gebruiker word opgeslagen in de SERVER. In tegenstelling tot een token waar de data van de gebruiker IN de token is opgeslagen. Sessions zijn ook makkelijker te implementeren dan tokens.

### Onze keuze: Session
We hebben gekozen om sessions te gebruiken. Gegevens van gebruikers in een cookie stoppen leek niet heel veilig dus daar hebben we niet voor gekozen. Tokens zijn voor onze huidige applicatie niet perse nodig, omdat onze app geen third-party app zal gebruiken. Dus de keuze werd sessions. Sessions zijn ook makkelijker te implementeren en voldoet aan wat ik wil bouwen.

### Hoe sessions in onze app is gebruikt:
We gebruik een package genaamd ‘express-session’. Deze word ge required in de index.js

```js
const session = require('express-session')
```js

Bij elke request word er een sessionid aangemaakt.

```js
app.use(
    session({
        secret: process.env.SESSION_KEY,
        resave: true,
        saveUninitialized: true,
        cookie: { maxAge: 600000 },
    })
)
```

De session word aangemaakt doormiddel van een secret key dat in de `.env` bestand staat. In de cookie object word er met `maxAge` aangegeven hoelang een cookie mag bestaan.

Na het inloggen moet er worden onthouden welke gebruiker er is ingelogd:

```js
req.session.user = { userID: checkUser[0]['_id'] }
```

In req.session word er een nieuwe property aangemaakt met daarin een object dat de userID van de gebruiker bevat.
Telkens wanneer de client vanaf nu een request maakt naar de server, word sessionsID meegenomen en kan de user property gelezen worden. 

## Hoe we inloggen hebben geïmplementeerd 
Er is 1 package nodig om met sessions te werken dat heet ‘express-session’. De word ge required in de index.js. 

```js
const session = require(‘express-session’)
```

Voor het maken van het inloggen moet de gebruiker input gecheckt worden met wat er in de database staat. Wanneer de gegevens (email en wachtwoord) overeenkomen met wat er in de database staat, dan zou een gebruiker ingelogd moeten zijn om dan de app verder te kunnen gebruiken. Dit is de code:

```js
app.post('/home', async (req, res) => {
    // check if email exist in database
    const checkUser = await Users.find({ Email: req.body.email })
    // if user with this email exist check if given password is correct
    if (checkUser.length !== 0) {
        const dbpw = checkUser[0]['Password']
        const cmp = await bcrypt.compare(req.body.password, dbpw)
        // when password is identical with the one in the database, create a session with user ID
        if (cmp) {
            req.session.user = { userID: checkUser[0]['_id'] }
            userInfo = await Users.find({ _id: req.session.user.userID })
            res.render('preference', { userinfo: userInfo })
        }
    } else {
        // show error message when password and email are wrong
        res.render('inloggen', {
            errorMessage: 'Combinatie email en wachtwoord onjuist',
            errorClass: 'errorLogin',
            emailInput: req.body.email,
            passwordInput: req.body.password
        })
    }
})
```

Er is een route heet POST `'/home'` dat het inloggen afhandelt. In de `request.body` staan de email en wachtwoord dat is ingevuld door de gebruiker. Wanneer er een request word gemaakt word er gecheckt of de email in de database voorkomt.

```js
const checkUser = await Users.find({ Email: req.body.email })
```

De output word opgeslagen in een variabele `checkUser`. In de checkUser staan alle gegevens van die gebruiker wanneer die bestaat. In een if statement word er gekeken of de gebruiker bestaat. Wanneer dat het geval is word de wachtwoord uit de database gehaald. 

```js
if (checkUser.length !== 0) {
    const dbpw = checkUser[0]['Password']
    const cmp = await bcrypt.compare(req.body.password, dbpw)
```

Het wachtwoord in de database is een hash. Die word doormiddel van Bcrypt vergeleken met het wachtwoord dat is ingevuld door de gebruiker. In een if statement word er gekeken of het wachtwoord overeenkomt of niet. 

```js
if (cmp) {
    req.session.user = { userID: checkUser[0]['_id'] }
    userInfo = await Users.find({ _id: req.session.user.userID })
    res.render('preference', { userinfo: userInfo })
} 
```

Dan word er een sessie aangemaakt en komt de gebruiker in de homepagina. 

Wanneer email of wachtwoord niet correct is, word de gebruiker teruggeleid naar de inlogpagina en zal er een error melding tevoorschijn komen.

# uitloggen

Om de gebruiker uit te loggen is er een nieuwe route aangemaakt genaamd POST `'/uitloggen'`. Wanneer de gebruiker op uitloggen klikt word deze route aangeroepen en zal de gebruiker worden uitgelogd en verstuurd worden naar ene nieuwe pagina. Hier de code:

```js
.post('/logout', (req, res) => {
        // when user logs out destroy the session
        req.session.destroy()
        // display success message in inlog page 
        res.render('inloggen', {
            errorMessage: 'u bent succesvol uitgelogd!',
            errorClass: 'successLogout',
            emailInput: '',
            passwordInput: '',
        })
    })
```

Met `req.session.destroy()` word de huidige session vernietigd waarna de gebruiker terug word gestuurd naar de inlogpagina met een bericht dat uitloggen succesvol was.

# Authorization 
Authorization is het checken of iemand bepaalde rechten heeft om iets te doen of te bekijken. Om te voorkomen dat iemand iets bekijkt of doet is authorization handig. In onze app kunnen we dit toepassen door mensen die niet ingelogd zijn bepaalde pagina’s niet te laten zien. Hier de code:

```js
const authorizeUser = (req, res, next) => {
    if (!req.session.user) {
        res.status(401).render('401')
    } else {
        next()
    }
}
```

Er is een functie aangemaakt met als parameters de `req, res, next`. Er word binnen de if statement gecheckt of `req.session.user` leeg is. Als die leeg is word er als response een 401 pagina verstuurd. Als die niet leeg is dan moet express de volgende middleware uitvoeren.

Deze functie word bij alle get requests toegevoegd zoals hier:

```js
    .get('/results', authorizeUser, async (req, res) => {
       // code voor ‘/results’ pagina
    })
```

Als iemand hier `‘/results’` pagina wil bereiken en diegene is niet ingelogd, dan zal de `authorizeUser` functie een 401 pagina genereren.

Als iemand hier `‘/results’` pagina wil bereiken en die persoon in WEL ingelogd, dan zal de `authorizeUser` functie met `next()` de volgende middleware uitvoeren en dat is in dit geval de code voor GET `‘/results’` route.

#### Bronnen
* Difference between cookies, session and tokens:
https://www.youtube.com/watch?v=GhrvZ5nUWNg

* session vs tokens:
https://www.youtube.com/watch?v=UBUNrFtufWo

* sessions vs localstorage vs cookies:
https://www.youtube.com/watch?v=GihQAC1I39Q

* Basic gebruik van express-session package:
https://www.tutorialspoint.com/expressjs/expressjs_authentication.htm

* Verschil tussen max-age en expires:
https://mrcoles.com/blog/cookies-max-age-vs-expires/ 

* Hoe session laten verlopen
https://www.geeksforgeeks.org/how-to-expire-session-after-1-min-of-inactivity-in-express-session-of-express-js/

* Session beëindigen voor het uitloggen:
https://stackoverflow.com/questions/5573256/how-to-end-a-session-in-expressjs
