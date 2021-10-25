### Dag 1 (25-10-2021)
Vandaag is de tech track dan begonnen. Ik heb kennis mogen maken met de docenten en mijn mede-studenten. Ook ben ik ingedeeld in een support group waarmee ik in iedergeval de komende 2 weken mee ga samen werken. We hebben eerst een enquette moeten invullen. De antwoorden uit deze enquette zullen een dataset gaan vormen waarmee we gaan werken. Nadat we deze enquette hadden ingevuld, was het de bedoeling om de ontvangen dataset op te schonen. Ik heb nu op de planning staat om morgen een code te gaan zoeken om deze dataset te kunnen opschonen. De bedoeling is vooral dat alles dezelfde spelling heeft en dat alles bijvoorbeeld wel of geen hoofdletters heeft.

Om een beetje te gaan testen met de dataset ben ik met een stukje code gaan proberen om alle antwoorden op een vraag in de console te laten verschijnen. Dit heb ik met onderstaande code gedaan.

```js
var test = require('./dataset.json')

for(var i = 0; i < test.length; i++) {
    console.log(test[i]['Wat is je oogkleur?'] )
}
```
Het resultaat die ik in de console kreeg is hier onder te zien. <br/> <br/>
<img width="334" alt="Schermafbeelding 2021-10-25 om 23 54 55" src="https://user-images.githubusercontent.com/66092262/138776580-521be40b-9f5f-4018-befc-096308f534fb.png">