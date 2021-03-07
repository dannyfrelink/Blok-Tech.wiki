## Scope

In JavaScript wordt er vaak gesproken over de term _Scope_. Binnen deze term zijn er twee verschillende vormen, namelijk de _Local Scope_ en de _Global Scope_. Het onderscheidt tussen de twee is de locatie waar de variabele genesteld is.

### Local Scope

Bij de Local Scope wordt de variabele die bij de functie hoort genesteld binnen de functie. Doordat het binnen de functie verwerkt is, kan deze variabele ook alleen maar binnen deze functie aangeroepen worden. Dit betekent dus dat de variabele local is in de functie. Hieronder is een voorbeeld te zien van een Local Scope:

```js
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

### Global Scope

Wanneer een variabele buiten de functie wordt aangemaakt, wordt er gesproken van een _Global Scope_. Doordat de variabele buiten de functie is aangemaakt, is het mogelijk om deze variabele in het gehele JavaScript bestand te gebruiken, wat het dus global maakt. Hieronder is een voorbeeld te zien van een Global Scope:

```js
var carName = "Volvo";

// code here can use carName

function myFunction() {

  // code here can also use carName

}
```

### Automatische Global Scope

Wanneer er een variabele binnen een functie wordt aangemaakt, maar er geen var, const of let aan mee wordt gegeven. Wordt er vanuit gegaan dat deze variabele global is. In dit geval wordt deze variabele dus automatisch toegevoegd aan de Global Scope. Hieronder is een voorbeeld te zien van een Automatische Global Scope, waarbij _carName_ dus automatisch een Global Scope is geworden:

```js
myFunction();

// code here can use carName

function myFunction() {
  carName = "Volvo";
}
```

## Bronnen

Scope: JavaScript Scope. (z.d.). W3schools. Geraadpleegd op 4 maart 2021, van https://www.w3schools.com/js/js_scope.asp#:%7E:text=JavaScript%20has%20function%20scope%3A%20Each,visible)%20from%20outside%20the%20function.