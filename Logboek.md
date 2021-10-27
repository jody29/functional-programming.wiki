## 📅 Dag 1 (25-10-2021)
### Wat heb ik gedaan?
* kennis gemaakt met de docenten en mede-studenten.
* ingedeeld in een support group
* enquete voor dataset ingevuld
* repo aangemaakt
* dataset opgehaald
* values van dataset loggen in de console

### Waar liep ik tegen aan?
Tot zover liep ik nog nergens echt tegen aan. Enigste minpuntje is vooral dat ik niet echt concreet weet wat nou van ons verwacht gaat worden, maar dit komen we waarschijnlijk later wel te weten. Vandaag was volgens mij vooral beetje uitproberen.

### Wat ga ik morgen doen?
Morgen wil ik vooral verder gaan puzzelen met de dataset en kijken of ik de dataset kan gaan filteren op bepaalde dingen of kan sorteren op bijvoorbeeld alfabetische volgorde.

## 📅 Dag 2 (26-10-2021)
### Wat heb ik gedaan?
* feedback gevraagd bij mede-studenten
* data ophalen met fetch functie
* data values omzetten naar een string en lower case.
* values in een array zetten.
* values in array alfabetisch gesorteerd.

### Waar liep ik tegen aan?
Ik liep vandaag vooral vast toen ik probeerde om alleen de values op een specifieke vraag te krijgen. Dit was echt wel een tijdje trial and error en heel veel stack overflow pagina's bekijken. Uiteindelijk na heel veel verschillende dingen te proberen is het me wel gelukt.

### Wat ga ik morgen doen?
Morgen wil ik gaan kijken of ik ervoor kan zorgen dat de keys in de objecten aangepast kunnen worden van de gehele vraag naar gewoon een kort steekwoord. Hierdoor wordt het misschien een stuk overzichtelijker en makkelijker om dingen terug te vinden.

```js
let huisdieren = []

const test = fetch('./dataset.json')
.then(results => results.json())
.then(data => data.forEach(function(item, index, array) {
    huisdieren.push(item['Wat is je favoriete soort huisdier?'].toString().toLowerCase())
    huisdieren.sort()
}))

console.log(huisdieren)
```

Mijn doel voor morgen is dat ik de antwoorden kan controleren op spelling en hiermee de dataset goed kan opschonen. Ook wil ik kijken of ik de antwoorden op de webbrowser kan laten verschijnen.

## 📅 Dag 3 (27-10-2021)
### Wat heb ik gedaan?
* feedback gevraagd bij mede-studenten
* keys van de objecten aangepast
* veel stack overflow bekeken

### Waar liep ik tegen aan?
Vandaag had ik vooral moeite met het aanpassen van de keys in de objecten. Ik dacht op een gegeven moment dat ik het wel had, maar dit bleek dus niet zo te zijn. Na heel veel stack overflow en verschillende inputs van mede-studenten uit mijn support group is het me soort van gelukt om de keys in het object aan te passen. Ben er dus nog niet helemaal 100% zeker van. Ook vond ik het erg onhandig dat er vanaf 12.45 geen docenten meer aanwezig waren, waardoor ik niet makkelijk iets kon vragen als ik ergens mee vast zit. Het was voor mij ook erg onduidelijk of ik nou erg vooruit loop, op schema loop of juist achter loop.

### Wat ga ik morgen doen?
Ik denk dat ik me nu gewoon vooral ga focussen om meer functional programming toe te passen. Ook wil ik me meer gaan focussen om gewoon de data op te schonen. Ook ga ik kijken bij andere support groups. Ik wil namelijk graag weten hoe ver anderen zijn en wat ik eventueel nog meer zou kunnen doen.