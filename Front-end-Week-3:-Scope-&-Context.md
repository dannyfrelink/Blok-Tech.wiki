## Scope

In JavaScript wordt er vaak gesproken over de term _Scope_. Binnen deze term zijn er twee verschillende vormen, namelijk de _Local Scope_ en de _Global Scope_. Het onderscheidt tussen de twee is de locatie waar de variabele genesteld is.

### Local Scope

Bij de Local Scope wordt de variabele die bij de functie hoort genesteld binnen de functie. Doordat het binnen de functie verwerkt is, kan deze variabele ook alleen maar binnen deze functie aangeroepen worden. Dit betekent dus dat de variabele local is in de functie. Hieronder is een voorbeeld te zien van een Local Scope:

```
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

### Global Scope

Wanneer een variabele buiten de functie wordt aangemaakt, wordt er gesproken van een _Global Scope_. Doordat de variabele buiten de functie is aangemaakt, is het mogelijk om deze variabele in het gehele JavaScript bestand te gebruiken, wat het dus global maakt. Hieronder is een voorbeeld te zien van een Global Scope:

```
var carName = "Volvo";

// code here can use carName

function myFunction() {

  // code here can also use carName

}
```

### Automatische Global Scope

Wanneer er een variabele binnen een functie wordt aangemaakt, maar er geen var, const of let aan mee wordt gegeven. Wordt er vanuit gegaan dat deze variabele global is. In dit geval wordt deze variabele dus automatisch toegevoegd aan de Global Scope. Hieronder is een voorbeeld te zien van een Automatische Global Scope, waarbij _carName_ dus automatisch een Global Scope is geworden:

```
myFunction();

// code here can use carName

function myFunction() {
  carName = "Volvo";
}
```

## Context

Bij JavaScript gebruiken _this_ op dezelfde manier als in de natuurlijke taal. We schrijven liever deze zin: "My mom turned blue, this is very concerning.", in plaats van "My mom turned blue. My mom turning blue is very concerning.". Doordat we de context weten van _this_, weten we wat zo concerning is. In Javascript geldt hiervoor het volgende. We gebruiken _this_ als een shortcut/verwijzing. Het verwijst naar objecten/variabelen en we gebruiken het in context.

### Global Context

Wanneer je iemand hoort zeggen "This is very concerning", probeer je hoogstwaarschijnlijk _this_ te connecten aan dingen op je heen of de laatste situatie. In de browser gebeurd die ook heel vaak. Door vele developers wordt _this_ toegevoegd, zonder hier enige context aan mee te geven. Onze browser doet vervolgens heel hard z'n best om te _this_ te begrijpen in referentie tot een global object. Hieronder is te zien dat _this_ buiten een functie verwijst naar het global object (window object):

```
var a = 15;
console.log(this.a);
// => 15
console.log(window.a);
// => 15
```

### Function Context

In de natuurlijke taal kan _this_ op dezelfde manier gebruikt worden, maar een compleet verschillende context en betekenis met zich mee brengen. In JavaScript geldt dit hetzelfde. Context is gerelateerd aan objecten. Het verwijst naar het object die zich binnen de functie, die wordt uitgevoerd, bevindt. Hieronder is een voorbeeld te zien waarbij de resultaten van de console.log de volgende betekenis hebben: 
- True = nog steeds in Global Context;
- False = functie is aangeroepen als methode van een object;
- True = functie is aangeroepen als methode van een object;
- False = functie is aangeroepen als methode van object 'y_obj', dus dat is de context.

```
function fx () {
    return this;
}

var obj = {
    method: function () {
        return this;
    }
};

var x_obj = {
    y_obj: {
        method: function () {
            return this;
        }
    }
};

console.log(fx() === window);
// => True
console.log(obj.method() === window);
// => False
console.log(obj.method() === obj);
// => True
console.log(x_obj.y_obj.method() === x_obj)
// => False
```

## Bronnen

Scope: JavaScript Scope. (z.d.). W3schools. Geraadpleegd op 4 maart 2021, van https://www.w3schools.com/js/js_scope.asp#:%7E:text=JavaScript%20has%20function%20scope%3A%20Each,visible)%20from%20outside%20the%20function.

Context: Witkowski, M. (2017, 6 oktober). The many faces of `this` in javascript. Pragmatists. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e