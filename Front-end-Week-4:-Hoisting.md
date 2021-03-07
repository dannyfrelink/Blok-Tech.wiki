## Hoisting

Het JavaScript begrip _Hoisting_ is het standaard gedrag van JavaScript om alle declaraties van variabelen naar de bovenkant van de huidige scope te plaatsen (huidige script of huidige functie). Doordat dit gebeurt, kan een variabele (aangeroepen met var) aangeroepen worden, nadat deze al eerder een waarde heeft gekregen. Hieronder zijn twee voorbeelden te zien die hetzelfde werken, maar anders opgesteld zijn.

**Voorbeeld 1:**
```js
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

**Voorbeeld 2:**
```js
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

### Let & Const

Declaraties van variabelen die aangeroepen worden met _let_ of _const_ worden ook naar boven verplaatst, maar krijgen geen waarde. Deze variabelen kunnen pas gebruikt worden als deze ervoor worden aangemaakt. Onderstaand zijn twee voorbeelden te zien van wanneer het niet werkt, waarbij bij de _let_ een ReferenceError en bij de _const_ een syntax error plaatsvindt.

**Voorbeeld let:**
```js
carName = "Volvo";
let carName;
```

**Voorbeeld const:**
```js
carName = "Volvo";
const carName;
```

### Waardes geen Hoisting

Wanneer er een variabele is aangemaakt onder aan het bestand en hieraan een bepaalde waarde wordt gegeven, wordt door Hoisting de variabele naar boven verplaatst. Echter wordt de waarde van deze variabele niet ook naar boven verplaatst en krijgt deze variabele dus geen waarde met zich mee. De twee voorbeelden hieronder zijn in werking hetzelfde. Wanneer op de wijze van voorbeeld 1 geschreven wordt, wordt het door JavaScript als voorbeeld 2 gelezen.

**Voorbeeld 1:**
```js
var x = 5; // Initialize x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

var y = 7; // Initialize y
```

**Voorbeeld 2:**
```js
var x = 5; // Initialize x
var y;     // Declare y

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

y = 7;    // Assign 7 to y
```

### Bronnen:

JavaScript Hoisting. (z.d.). W3schools. Geraadpleegd op 6 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp