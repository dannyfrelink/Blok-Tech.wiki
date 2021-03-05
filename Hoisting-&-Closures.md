## Hoisting

Het JavaScript begrip _Hoisting_ is het standaard gedrag van JavaScript om alle declaraties van variabelen naar de bovenkant van de huidige scope te plaatsen (huidige script of huidige functie). Doordat dit gebeurt, kan een variabele (aangeroepen met var) aangeroepen worden, nadat deze al eerder een waarde heeft gekregen. Hieronder zijn twee voorbeelden te zien die hetzelfde werken, maar anders opgesteld zijn.

**Voorbeeld 1:**
```
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

**Voorbeeld 2:**
```
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

### Let & Const

Declaraties van variabelen die aangeroepen worden met _let_ of _const_ worden ook naar boven verplaatst, maar krijgen geen waarde. Deze variabelen kunnen pas gebruikt worden als deze ervoor worden aangemaakt. Onderstaand zijn twee voorbeelden te zien van wanneer het niet werkt, waarbij bij de _let_ een ReferenceError en bij de _const_ een syntax error plaatsvindt.

**Voorbeeld let:**
```
carName = "Volvo";
let carName;
```

**Voorbeeld const:**
```
carName = "Volvo";
const carName;
```

### Waardes geen Hoisting

Wanneer er een variabele is aangemaakt onder aan het bestand en hieraan een bepaalde waarde wordt gegeven, wordt door Hoisting de variabele naar boven verplaatst. Echter wordt de waarde van deze variabele niet ook naar boven verplaatst en krijgt deze variabele dus geen waarde met zich mee. De twee voorbeelden hieronder zijn in werking hetzelfde. Wanneer op de wijze van voorbeeld 1 geschreven wordt, wordt het door JavaScript als voorbeeld 2 gelezen.

**Voorbeeld 1:**
```
var x = 5; // Initialize x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

var y = 7; // Initialize y
```

**Voorbeeld 2:**
```
var x = 5; // Initialize x
var y;     // Declare y

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

y = 7;    // Assign 7 to y
```

## Closures

Closures geeft de gebruiker de mogelijkheid om in een _inner function_ toegang te krijgen tot variabelen die in _outer functions_ zijn aangemaakt. Iedere keer dat een nieuwe function wordt aangemaakt, wordt hierbij ook closures aangemaakt. In onderstaand voorbeeld is te zien hoe in de outer function _init()_ een variabele genaamd 'name' en een inner function genaamd 'displayName' wordt aangemaakt. Door het gebruik van closures kan in de inner function nu ook de variabele die in de outer function staat worden gebruikt.

```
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
```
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
```
var myFunc() {
  var name = 'Mozilla';
  alert(name);
}
```