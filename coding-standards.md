# Coding Standards
Voorafgaand het project hebben we een paar afspraken gemaakt over hoe we de code vormgeven. Dit doen wij om de verschillen in manier van coderen willen beperken zodat de leesbaarheid goed blijft voor eventueel andere programmeurs die dit project over willen nemen/verbeteren.

## HTML
Voor HTML hielden wij het best beperkt als je naar de regels kijkt, dit omdat er niet al te veel nieuwe HTML nodig was om te schrijven.
* Alles goed nesten
* Minimaal aantal div'jes gebruiken
* Duidelijke classes/names geven aan de betreffende elementen

## JS/EJS
* We schrijven es6, dit houdt in dat we arrow functions schrijven en zo min mogelijk gebruik maken van _var_.

```js
// Wrong
var data = data

var doSomething = function() {
console.log('do something')
}

// Good
const data = data
let data = data

const doSomething = () => {
console.log('do something')
}
```
* We schrijven functies, variabelen en bestandsnamen allemaal in cammelCase, dus we maken geen gebruik van dashes of underscores 
* Alle helper functions voor de client side staan allemaal in de script.js file

---

## CSS
Voor CSS hebben ook een aantal regels opgesteld:

* Categoriseer de css per pagina
* Werk van boven naar beneden zoals het in html genest staat
Voorbeeld:
```
//HTML
<main>
    <div>
        <ul>
            <li>
            </li>
        </ul>
    </div>
</main>
```

```
//CSS
main{
    //code
}

main div {
    //code
}

main div ul{
    //code
}

main div ul li{
    //code
}
```
Dit zorgt er voor dat wij makkelijk door onze css heen kunnen zonder dat wij overzicht kwijt raken en geen idee meer hebben waar wat staat.