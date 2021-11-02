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




