## Closures

Closures geeft de gebruiker de mogelijkheid om in een _inner function_ toegang te krijgen tot variabelen die in _outer functions_ zijn aangemaakt. Iedere keer dat een nieuwe function wordt aangemaakt, wordt hierbij ook closures aangemaakt. In onderstaand voorbeeld is te zien hoe in de outer function _init()_ een variabele genaamd 'name' en een inner function genaamd 'displayName' wordt aangemaakt. Door het gebruik van closures kan in de inner function nu ook de variabele die in de outer function staat worden gebruikt.

```js
function init() {
  var name = 'Mozilla';                 // name is a local variable created by init
  function displayName() {              // displayName() is the inner function, a closure
    alert(name);                        // use variable declared in the parent function
  }
  displayName()
}
init()
```

Hieronder is in voorbeeld 1 te zien hoe ervoor wordt gezorgd dat alle data die in de inner function staan, ook te verkrijgen zijn in de outer function. Door gebruik te maken van _return_ zorg je ervoor dat de inhoud van een function hier wordt geplaatst. In het tweede voorbeeld is dus te zien hoe deze code uiteindelijk door JavaScript gelezen zal worden.

**Voorbeeld 1:**
```js
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

**Voorbeeld 2:**
```js
var myFunc() {
  var name = 'Mozilla';
  alert(name);
}
```

### Bronnen

Closures. (z.d.). Mozilla. Geraadpleegd op 6 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Ram, P. (2018, 16 januari). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4