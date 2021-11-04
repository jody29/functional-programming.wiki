# Functional Programming

## Introductie
Functional Programming is een programmeer pattern waarin alles wordt verbonden op een wiskundige manier. De focus ligt hier vooral op 'Wat wil je oplossen' in plaats 'hoe los je iets op'. Ook worden hier vooral expressies (produceren van waarde) gebruikt in plaats van statements (toewijzen van variabelen).

## Pure functies
* Pure functies produceren altijd dezelfde output
* Hebben geen side-effects, zoals aanpassen van lokale/globale variabelen
* Enigste resultaat is de waarde die in de return staat.

## Recursion (=Herhaling)
* Geen 'for' of 'while' loops
* Iteratie gaat door middel van herhaling

## Referentie Transparantie
* Voor een nieuwe waarde maak je een nieuwe variabel
* Dit voorkomt side-effects

## Functies zijn First-Class en kunnen Higher-order zijn
* Higher order functies zijn functies die andere als arguments en die kunnen ook weer functies terug sturen.

## Variabelen zijn niet aan te passen
* Wanneer je een variabel aanmaakt, weet je zeker dat dit variabel niet aangepast zal gaan worden.

## Voordelen en nadelen van functioneel programmeren
### Voordelen
* Pure functies zijn makkelijker te begrijpen.
* Makkelijk leesbaar.
* Testen en debuggen is makkelijk.
* Functies kunnen hergebruikt worden.

### Nadelen
* Soms kan het schrijven van pure functies het lezen van de code lastiger maken.
* Herhaling in plaats van loops kan soms moeilijk zijn.
* Pure functies schrijven is makkelijk, maar om ze te combineren is lastig.
* Het kan de uitvoering van de code vertragen.

## Hoe heb ik dit zelf toegepast?
Ik heb in mijn eigen project alle functies parameters meegegeven. Hierdoor kan ik deze functies later oproepen en arguments meegeven. Het variabel 'word' kan nu niet buiten de functie aangepast worden. Ook heeft de functie maar 1 return value.
```js
function directionToEmoji(data, key) {
    data.map(obj => {
        let word = obj[key]
        directions.map(item => {
            return item.direction === word ? obj[key] = item.emoji : {[key]: obj[key]}
        })
    })
}
```
Ook heb ik alle functies in modules gezet. Zo kan ik al deze modules zo importeren en vervolgens de functies oproepen.

```js
import changeKey from './change-key.js'
import removeCaps from './filters/remove-caps.js'
import removeQuestionMark from './filters/remove-question.js'
import removeStripes from './filters/remove-stripes.js'
import checkIfEmpty from './filters/check-empty.js'
import colorToHex from './filters/color-to-hex.js'
import renderData from './filters/render-data.js'
import directionToEmoji from './filters/direction-to-emoji.js'
import removeSpace from './filters/remove-space.js'
```

## Bronnen
GeeksforGeeks. (2021, 31 augustus). Functional Programming Paradigm. Geraadpleegd op 4 november 2021, van https://www.geeksforgeeks.org/functional-programming-paradigm/
