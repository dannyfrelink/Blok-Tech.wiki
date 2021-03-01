## Text Editor

Voor het coderen, maak ik gebruik van Visual Studio Code. Hier werk ik al mee sinds het begin van deze studie, aangezien deze werd aangeraden door de docenten, en ben ik dus erg gewend aan geraakt. Ook het uiterlijk hiervan is voor mij heel bekend geworden en vind ik dus makkelijk om te lezen en te begrijpen. Ik heb geprobeerd om andere kleurenthema's toe te voegen en, ook al denk ik dat ik hier vast ook gewend aan zou kunnen raken, heb ik gekozen om het bij het Default kleurenthema te houden. 

Verder heb ik gekeken naar het aanpassen van verschillende settings in mijn Code Editor. Hierbij heb ik gekozen om het grotendeels hetzelfde te houden, wederom omdat ik hier gewend aan ben, maar toch twee kleine aanpassingen te maken. Zo heb ik mijn Font Size met 1 pixel vergroot, zodat het iets beter leesbaar is, maar niet te groot is voor mijn scherm. Verder heb ik ervoor gekozen om Word Wrap aan te zetten, zodat, wanneer mijn code aan de zijkant het scherm uit loopt, het op de regel eronder verder loopt. Dit deed ik voorheen vaak met 'toggle word wrap', maar wordt vanaf nu dus automatisch gedaan.

## Linters

Aangezien ik nog nooit heb gewerkt met linters, moest ik eerst beginnen met onderzoek doen naar welke verschillende opties er allemaal waren. Al snel vond ik deze drie opties: ktlint, tslint en eslint. Aangezien er intens veel opties zijn, besloot ik om mij te richten op deze drie in mijn verdere onderzoek.

### Ktlint

Ktlint heeft geen configuration file en houdt hiermee dus "officiële" stijl aan. Hierdoor geeft het minder mogelijkheden om erover te discussiëren, wat het erg efficiënt maakt. Wanneer je op zoek bent naar een linter die simpelweg errors highlight en stukjes code formatting automatisch fixt, is ktlint de beste optie. Het voert beide taken goed uit d.m.v. een moeiteloze, voor de hand liggende setup. Je hoeft met ktlint dus niet zelf na te denken over het creëren van je eigen stijl.

Wanneer ik meer informatie naast deze website wilde proberen op te zoeken over ktlint, kon ik weinig vinden. Ook het vinden van een eventuele download mogelijkheid was nergens te bekennen. Om deze reden heb ik besloten om geen gebruik te gaan maken van ktlint.

### Tslint

Tslint kwam ik tegen in de extension workshop en besloot ik zelf uit te gaan proberen. De werking van tslint vond ik lastig om te begrijpen, omdat ik weinig uitleg hierover kon terugvinden. Hierin merkte ik wel dat tslint niet één van de grootste linters is. Na een lange tijd geprobeerd te hebben om dit fatsoenlijk aan de praat te krijgen, besloot ik om deze linter links te laten liggen en verder te kijken.

### Eslint

Aangezien ik over eslint maar weinig tekstuele uitleg kon vinden, besloot ik om het zelf uit te gaan testen. Ik heb hiervoor eerst eslint gedownload in mijn terminal, zodat deze in mijn devDependencies terecht kwam. Hierna ging ik kijken wat dit voor effect had op mijn werk. Ik had toestemming gegeven om al mijn werk te bekijken, maar er gebeurde maar niks. 

Vervolgens heb ik een YouTube video gekeken die meer uitleg gaf over het customizen van eslint. Dit zag er allemaal erg handig uit, maar kreeg ik niet aan de praat. Uiteindelijk vond ik in de extension market ook eslint terug en besloot ik 'm daar te installeren. Bij deze uitleg stond dat je een code moest invullen in je terminal en dit besloot ik te doen. Nadat ik dit had gedaan, kreeg ik de opties die ik eerder in de YouTube video had gezien. Deze stappen heb ik allemaal gevolgd en vervolgens werd een .eslintrc.json file toegevoegd met mijn regels.

Nadat ik een tijdje heb geprobeerd om te werken met eslint en mijn errors hiermee heb aangepast, ben ik tot de conclusie gekomen dat ik eslint erg prettig vind werken. Ook het disabelen van eventuele errors vind ik erg handig om in mijn code toe te passen.

## Formatters

### Prettier

Als eerste ben ik begonnen met de formatter die ik het meeste voorbij heb zien komen en dat is Prettier. Aangezien ik er een hoop over zou kunnen lezen, maar misschien maar weinig van de werking zou begrijpen, besloot ik om het uit te gaan testen. Ik heb de hele download cyclus van Prettier doorlopen en vervolgens ging het aan het werk op mijn code.

Nadat Prettier al mijn code in de stijl had omgezet, merkte ik al gauw iets waar ik niet tevreden over was. Dit was dat de tabgrootte van Prettier 2 spaties is in plaats van 4. Ik vind dit erg onoverzichtelijk staan en dat wil ik dus aanpassen. Ik heb eindeloos onderzoek gedaan naar hoe dit kwam en, ook al heb ik vele manieren gevonden, helaas werkte er geen één voor mij. Ook al is de manier waarop alles werd aangepast allemaal goed, veranderd het het dus op een manier die mij niet aanspreekt en besloot ik dus verder te zoeken naar andere opties.

### Editorconfig

Aangezien het mij niet lukte om Prettier aan de praat te krijgen, besloot ik een commit terug te gaan en opnieuw te beginnen. Dit keer besloot ik om Editorconfig uit te gaan proberen in mijn code editor. Hiervoor heb ik deze in mijn terminal gedownload en vervolgens, zoals de beschrijving aangaf, een .editorconfig file aangemaakt. 

In deze file kan ik aangeven hoe ik wil dat mijn code editor eruit komt te zien. Denk bijvoorbeeld aan wat voor stijl ik wil gebruiken voor mijn indents en hoe groot deze moeten zijn. Hiermee heb ik even zitten spelen en ik besloot om de _'indent-style = tab'_ van de default "4" aan te passen naar "3", zodat mijn scherm iets compacter wordt.

Al met al ben ik erg tevreden over hoe Editorconfig werkt, maar vind ik het nog wel lastig om goed allemaal te kunnen vinden wat je er mee zou kunnen doen. Voor nu hou ik het bij het aanpassen van mijn indent-style en -size.

## Bronnen

https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

https://sourcelevel.io/blog/ktlint-or-detekt-which-linter-to-choose

https://www.youtube.com/watch?v=qhuFviJn-es

https://prettier.io/docs/en/options.html

https://www.youtube.com/watch?v=_fcQDS1iTPw

https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig