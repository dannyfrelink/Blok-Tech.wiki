## Context

Bij JavaScript gebruiken _this_ op dezelfde manier als in de natuurlijke taal. We schrijven liever deze zin: "My mom turned blue, this is very concerning.", in plaats van "My mom turned blue. My mom turning blue is very concerning.". Doordat we de context weten van _this_, weten we wat zo concerning is. In Javascript geldt hiervoor het volgende. We gebruiken _this_ als een shortcut/verwijzing. Het verwijst naar objecten/variabelen en we gebruiken het in context.

### Global Context

Wanneer je iemand hoort zeggen "This is very concerning", probeer je hoogstwaarschijnlijk _this_ te connecten aan dingen op je heen of de laatste situatie. In de browser gebeurd die ook heel vaak. Door vele developers wordt _this_ toegevoegd, zonder hier enige context aan mee te geven. Onze browser doet vervolgens heel hard z'n best om te _this_ te begrijpen in referentie tot een global object. Hieronder is te zien dat _this_ buiten een functie verwijst naar het global object (window object):

```js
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

```js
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

Context: Witkowski, M. (2017, 6 oktober). The many faces of `this` in javascript. Pragmatists. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e