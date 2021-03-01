## Text Editor

Voor het coderen, maak ik gebruik van Visual Studio Code. Hier werk ik al mee sinds het begin van deze studie, aangezien deze werd aangeraden door de docenten, en ben ik dus erg gewend aan geraakt. Ook het uiterlijk hiervan is voor mij heel bekend geworden en vind ik dus makkelijk om te lezen en te begrijpen. Ik heb geprobeerd om andere kleurenthema's toe te voegen en, ook al denk ik dat ik hier vast ook gewend aan zou kunnen raken, heb ik gekozen om het bij het Default kleurenthema te houden. 

Verder heb ik gekeken naar het aanpassen van verschillende settings in mijn Code Editor. Hierbij heb ik gekozen om het grotendeels hetzelfde te houden, wederom omdat ik hier gewend aan ben, maar toch twee kleine aanpassingen te maken. Zo heb ik mijn Font Size met 1 pixel vergroot, zodat het iets beter leesbaar is, maar niet te groot is voor mijn scherm. Verder heb ik ervoor gekozen om Word Wrap aan te zetten, zodat, wanneer mijn code aan de zijkant het scherm uit loopt, het op de regel eronder verder loopt. Dit deed ik voorheen vaak met 'toggle word wrap', maar wordt vanaf nu dus automatisch gedaan.

## Linters

Aangezien ik nog nooit heb gewerkt met linters, moest ik eerst beginnen met onderzoek doen naar welke verschillende opties er allemaal waren. Al snel vond ik deze drie opties: ktlint, eslint en tslint. Aangezien er intens veel opties zijn, besloot ik om mij te richten op deze drie in mijn verdere onderzoek.

### Ktlint

Ktlint heeft geen configuration file en houdt hiermee dus "officiële" stijl aan. Hierdoor geeft het minder mogelijkheden om erover te discussiëren, wat het erg efficiënt maakt. Wanneer je op zoek bent naar een linter die simpelweg errors highlight en stukjes code formatting automatisch fixt, is ktlint de beste optie. Het voert beide taken goed uit d.m.v. een moeiteloze, voor de hand liggende setup. Je hoeft met ktlint dus niet zelf na te denken over het creëren van je eigen stijl.

Wanneer ik meer informatie naast deze website wilde proberen op te zoeken over ktlint, kon ik weinig vinden. Ook het vinden van een eventuele download mogelijkheid was nergens te bekennen. Om deze reden heb ik besloten om geen gebruik te gaan maken van ktlint.

### Eslint

Aangezien ik over eslint maar weinig tekstuele uitleg kon vinden, besloot ik om het zelf uit te gaan testen. Ik heb hiervoor eerst eslint gedownload in mijn terminal, zodat deze in mijn devDependencies terecht kwam. Hierna ging ik kijken wat dit voor effect had op mijn werk. Ik had toestemming gegeven om al mijn werk te bekijken, maar er gebeurde maar niks. 

Vervolgens heb ik een YouTube video gekeken die meer uitleg gaf over het customizen van eslint. Dit zag er allemaal erg handig uit, maar kreeg ik niet aan de praat. Uiteindelijk had ik in een artikel gevonden dat je door npx te gebruiken ook een file kon aanmaken om eslint in te customizen. Dit was soort van gelukt, maar bracht een klein JSON documentje met zich mee en gaf eindeloos veel errors aan mijn document op onderdelen die ik samen met een docent heb uitgevoerd.

Aangezien dit mij allemaal erg onwaarschijnlijk leek, vond ik het behoorlijk veel werk om ervoor te zorgen dat eslint fatsoenlijk bij mij ging werken. Om die reden heb ik besloten om eslint weer te verwijderen en op zoek te gaan naar een andere linter.

### Tslint



## Formatters





https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

https://sourcelevel.io/blog/ktlint-or-detekt-which-linter-to-choose

https://www.youtube.com/watch?v=qhuFviJn-es

https://eslint.org/docs/user-guide/getting-started#:~:text=ESLint%20is%20a%20tool%20for,uses%20Espree%20for%20JavaScript%20parsing.