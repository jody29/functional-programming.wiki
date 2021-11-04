## Data sorteren 
Om een beetje dingetjes uit te proberen wat betreft data opschonen, heb ik een functie geschreven die de antwoorden op de vraag 'Kaas is ook een zoogdier' omzet naar lower case en vervolgens in een array zet. Als dit gedaan is dan sorteer ik de array op alfabetische volgorde
```js
fetch('./dataset.json')
.then(results => results.json())
.then(data => data.forEach(function(v, i, obj) {
    cleanData.push(data[i]['Kaas is ook een zoogdier?'].toString().toLowerCase())
    cleanData.sort()
```

## Keys aanpassen
Om de keys van de data overzichtelijker te krijgen, heb ik een functie geschreven die de keys aanpast naar een kortere string. Hierdoor zal de data overzichtelijker  en makkelijker op te halen zijn. Ik heb dit gedaan door eerst te itereren over alle keys in het object. Het switch statement kijkt vervolgens welke key het is en past deze key dan aan. Ook zorg ik ervoor dat de waarde van de oude key mee genomen wordt naar de nieuwe key. Anders krijgt de nieuwe key een waarde `undefined`

```js
Object.keys(v).forEach((key) => {
        switch(key) {
            case 'Wat is je favoriete soort huisdier?':
                changeKey(key, 'favPet', v)
                break;
            case 'Wat is je oogkleur?':
                changeKey(key, 'eyeColor', v)
                break;
            case 'Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?':
                changeKey(key, 'excitementLevel', v)
                break;
            case 'Kies zelf of je deze vraag beantwoord.':
                changeKey(key, 'chooseQuestion', v)
                break;
            case 'Wat is je favoriete datum?':
                changeKey(key, 'favDate', v)
                break;
            case 'Wat is je favoriete datum, maar nu in tekst!':
                changeKey(key, 'excitementLevel', v)
                break;
            case 'Wat is je favoriete zuivelproduct?':
                changeKey(key, 'favDairy', v)
                break;
            case 'Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)':
                changeKey(key, 'clothingColor', v)
                break;
            case 'Op welke verdieping van het TTH studeer je het liefst?':
                changeKey(key, 'favFloor', v)
                break;
            case 'Wat wil je worden als je groot bent?':
                changeKey(key, 'futureJob', v)
                break;
            case 'Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.':
                changeKey(key, 'futureJobyoung', v)
                break;
            case 'Kaas is ook een zoogdier?':
                changeKey(key, 'cheeseAnimal', v)
                break;
            case 'Als je later een auto zou kopen, van welk merk zou deze dan zijn?':
                changeKey(key, 'carBrand', v)
                break;
            case 'Wat is je favoriete windrichting?':
                changeKey(key, 'favDirection', v)
                break;
            default:
                key = 'none'
        }
    })

function changeKey(oldKey, newKey, v) {
    Object.assign(v, {[newKey]: v[oldKey].toString().toLowerCase()})
    delete v[oldKey]
    return v
}
```

Na wat feedback van mede-studenten kreeg ik vooral mee dat dit nog wel iets korter geschreven kan worden. Daarom heb ik een functie geschreven die 3 parameters opneemt, namelijk een: obj, oldKey en newKey. Nu zet ik voor de object.assign al de delete. Hierdoor wordt de code nog korter. De waarde die delete wordt is degene die achteraan tussen brackets staat.

```js
.then(data => data.map(obj => { // changing all the keys to simpler keys
    changeKey('Wat is je favoriete soort huisdier?', 'favPet', obj)
    changeKey('Wat is je oogkleur?', 'eyeColor', obj)
    changeKey('Wat is je favoriete windrichting?', 'favDirection', obj)
    changeKey('Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?', 'excitmentLevel', obj)
    changeKey('Kies zelf of je deze vraag beantwoord.', 'chooseAnswer', obj)
    changeKey('Wat is je favoriete datum?', 'dateFormat', obj)
    changeKey('Wat is je favoriete datum, maar nu in tekst!', 'dateString', obj)
    changeKey('Wat is je favoriete zuivelproduct?', 'favDairy', obj)
    changeKey('Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)', 'clothColor', obj)
    changeKey('Op welke verdieping van het TTH studeer je het liefst?', 'tthFloor', obj)
    changeKey('Wat wil je worden als je groot bent?', 'futureJob', obj)
    changeKey('Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.', 'earlyFutureJob', obj)
    changeKey('Kaas is ook een zoogdier?', 'cheeseAnimal', obj)
    changeKey('Als je later een auto zou kopen, van welk merk zou deze dan zijn?', 'futureCar', obj)
    
    return obj // returning data with new keys
}))

function changeKey(oldKey, newKey, obj) {
    delete Object.assign(obj, { [newKey]: obj[oldKey] })[oldKey] 
} 
``` 

## Data filteren
Ik heb de data op verschillende manieren gefilterd. Dit heb ik gedaan om de dataset een stuk overzichtelijker te maken.

### Checken of er iets ingevuld
Ik heb een functie aangemaakt die checkt of de data leeg is. Eerst wordt er gekeken of de data een string is en er wordt gekeken of de string lengte korter is dan 1. Als beide gevallen kloppen dan wordt de string aangepast naar 'Geen antwoord'. Als dit niet het geval is dan wordt de string teruggestuurd.

```js
function checkIfEmpty(str) { // funnction checks if a string is empty. If this is true, the function will return 'geen antwoord'
    return typeof str === 'string' && str.length < 1 ? 'geen antwoord' : str
} 
```

### Kleuren omzetten naar hex code
Voor mijn concept was het nodig om de kleuren om te zetten naar hexcode. Daarom heb ik eerst een json bestand gemaakt met de mogelijke kleuren en hun hexcodes. Vervolgens heb ik een functie geschreven die 2 parameters opneemt, namelijk de data en de key die aangepast moet worden. Ik heb de kleur die aangepast moet worden in een variabel gezet. Vervolgens loop ik door de kleuren uit het json bestand heen. Bij elke kleur wordt er gekeken of de kleur hetzelfde is als het woord. Als dit waar is dan wordt deze kleur omgezet in een hexcode. Als dit niet het geval is dan wordt het woord terug gestuurd.

```js
function colorToHex(data, key) { // this function has the data object and a key  as parameter
    data.map(obj => { // loops through the data objects
        let word = obj[key] // defining the color word
        colors.map(item => { // loops through the color array, each color has his own item
            if (item.color === word) { // checks if color name is equal to word
                return obj[key] = item.hex // if this is true, return the hexcode of the color
            } else {
                return {[key]: obj[key]} // if not true, return the color name
            }
        })
    })
}
```

### Windrichtingen omzetten naar emoji's
Voor mijn concept was het ook nodig om de windrichting om te zetten naar emoji's. Ik heb hier dezelfde methode gebruikt als bij de kleuren alleen nu heb ik een json bestand gemaakt met alle mogelijke windrichtingen en hun bijbehorende emoji. Vervolgens heb ik een functie geschreven die checkt of een waarde uit de survey hetzelfde is als een waarde in mijn json bestand.

```js
function directionToEmoji(data, key) {
    data.map(obj => {
        let word = obj[key]
        directions.map(item => {
            if (item.direction === word) {
                return obj[key] = item.emoji
            } else {
                return {[key]: obj[key]}
            }
        })
    })
}
```

### Alles omzetten naar kleine letters
Om alles gelijk te trekken heb ik alle strings omgezet naar kleine letters. Zo is het niet hoofdlettergevoelig. Ik heb in de functie eerst gecheckt of het wel een string is. Als dit het geval is dan wordt de string omgezet naar lowercase. Als dit niet het geval is dan wordt de string terug gestuurd.

```js
function removeCaps(str) { // function that has a string as parameter and returns this string in lowercase
    return typeof str === 'string' ? str.toLowerCase() : str 
} // i am using a ternary operator instead of an if/else statement here because this is shorter
```

### Verwijderen van vraagtekens
Om geen vraagtekens in mijn dataset te krijgen heb ik een functie geschreven die bij alle strings de vraagtekens verwijderd. De functie kijkt of het een string is. Als dit het geval is dan gaat er een replaceAll() method over de string heen. De eerste waarde in de replaceAll is wat je wilt verwijderen. De tweede waarde is waarmee je het wilt vervangen. Ik heb alle vraagtekens vervangen met niks.

```js
function removeQuestionMark(str) { // function removes question marks
    return typeof str === 'string' ? str.replaceAll('?', '') : str
} // checks if the parameter is a string. If true then remove all question marks. If not true then return string
```

### Verwijderen van spaties
Voor de kleuren en windrichtingen wilde ik dat alle strings geen spaties meer hadden. Daarom heb ik een functie geschreven die alle spaties in een string verwijderen. Dit heb ik gedaan door middel van een split() en join() method. De split() methode verwijderd een specifieke data en de join() methode voegt een bepaalde waarde weer toe.

```js
function removeSpace(str) {
    return typeof str === 'string' ? str.split(' ').join('') : str
}
```

### Verwijderen van streepjes
Om geen andere spelling te krijgen heb ik bij alle strings de streepjes verwijderd. Dit heb ik op dezelfde manier gedaan als bij de vraagtekens. Namelijk door middel van de replaceAll() method. 

```js
function removeStripes(str) {
    return typeof str === 'string' ? str.replaceAll('-', '') : str
}
```




