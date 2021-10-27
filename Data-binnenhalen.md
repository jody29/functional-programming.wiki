Om de data binnen te halen heb ik de dataset opgeslagen in een variabel en opgeroepen via een require method. Vervolgens heb ik de data door een for loop gaan halen om vervolgens alleen de antwoorden op een specifieke vraag te kunnen loggen in de console. Dit heb ik op de volgende manier gedaan.

```js
let test = require('./dataset.json')

for(var i = 0; i < test.length; i++) {
    console.log(test[i]['Wat is je oogkleur?'] )
}
```
Het resultaat die ik in de console kreeg is hier onder te zien. <br/> <br/>
<img width="334" alt="Schermafbeelding 2021-10-25 om 23 54 55" src="https://user-images.githubusercontent.com/66092262/138776580-521be40b-9f5f-4018-befc-096308f534fb.png">

Toen ik mijn code liet zien aan Jort kreeg ik vooral de feedback dat mijn code best wel out-dated is. Ik kreeg de tip om een fetch methode te gebruiken. Ik ben dus op google gaan zoeken hoe ik deze fetch methode kan gebruiken. Ik heb uiteindelijk gevonden hoe ik de fetch methode kan gebruiken en heb het uiteindelijk op de volgende manier gedaan.

```js
let huisdieren = []

fetch('./dataset.json')
.then(results => results.json())
.then(data => data.forEach(function(item, index, array) {
    huisdieren.push(item['Wat is je favoriete soort huisdier?'].toString().toLowerCase())
    huisdieren.sort()
}))

console.log(huisdieren)
```

Ik heb hier eerst een lege array aangemaakt waar ik data uit het json bestand wil opslaan. Vervolgens heb ik een fetch methode aangeroepen die de dataset ophaalt. Vervolgens maak ik een promise aan met results als parameter. De results.json() zorgt er uiteindelijk voor de het volledige JSON file wordt gelezen en vervolgens tot een JavaScript Object wordt gemaakt.