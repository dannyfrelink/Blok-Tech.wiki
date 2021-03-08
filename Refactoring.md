## Refactoring

Over het algemeen kan ik wel zeggen dat ik redelijk goed al bezig ben met het schrijven van goede kwaliteit code. Ik probeer op de meeste dingen te letten, zodat ik later niet opnieuw mijn code helemaal opnieuw hoef te gaan schrijven. Van de vijf dingen die we moesten vinden voor dit onderdeel, heb ik dan ook maar 2 (verschillende) dingen kunnen vinden. Het komt soms wel voor dat ik twee keer hetzelfde onderwerp heb moeten verbeteren, maar hier heb ik dan maar één voorbeeld van genomen.

### Function namen

Voor het eerste onderdeel van het refactoren van mijn code besloot ik om te gaan kijken naar de namen van mijn functions. Aangezien de naam van de function duidelijk moest maken wat de functie precies uitvoert, heb ik de code die hieronder staat aangepast. Hierbij heb ik de naam van de function van _display_ aangepast naar _displayLabel_.

**Before:**
```js
function display() {
	let found = false;

	imageLabels.forEach(function (imageLabel, index) {
		imageLabel.childNodes.forEach(function (childNode) {
			if (childNode.tagName !== `IMG` && !found) {
				found = true;
				imageLabels[index + 1].style.display = `block`;
			}
		});
	});
}
```

**After:**
```js
function displayLabel() {
	let found = false;

	imageLabels.forEach(function (imageLabel, index) {
		imageLabel.childNodes.forEach(function (childNode) {
			if (childNode.tagName !== `IMG` && !found) {
				found = true;
				imageLabels[index + 1].style.display = `block`;
			}
		});
	});
}
```

### Code identing

Vervolgens ben ik gaan kijken naar mijn consistentie in het indenten van mijn code. Over het algemeen ben ik hier vrij goed mee bezig en probeer ik hier al veel op te letten. Echter kwam ik erachter dat er toch nog af en toe een foutje in zat, zoals hieronder te zien is:

**Before:**
```html
<section class="landen">
        <p>Dit zijn de landen waar jij graag naar toe wilt: 
	<div>
	{{#each countriesDB.landen}}
	<label>
	{{this}}
	</label> 
	{{/each}}
	</div>
	</p>
</section> 
```

**After**
```html
<section class="landen">
        <p>Dit zijn de landen waar jij graag naar toe wilt: 
		<div>
			{{#each countriesDB.landen}}
				<label>
					{{this}}
				</label> 
			{{/each}}
		</div>
	</p>
</section> 
```