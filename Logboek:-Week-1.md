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
Vandaag ben ik feedback gaan vragen naar mijn stuk code bij mede studenten. Hier kwam ik erachter dat wat ik deed veel makkelijker kan door middel van fetch. Daarom ben ik nu mijn JSON dataset gaan ophalen met een fetch functie. Vervolgens heb ik deze data omgezet naar een string en ook alles omgezet naar lower case. Alle resultaten push ik vervolgens ook naar een array. De resultaten in de array heb ik daarna ook nog alfabetisch gesorteerd. Dit heb ik met het volgende stukje code gedaan.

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