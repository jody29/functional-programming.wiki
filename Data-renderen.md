# Data renderen
Om een representatie te maken van de opgeschoonde data, ben ik de data gaan renderen in de browser. Ik heb ervoor gekozen om de favoriete windrichtingen en de oogkleuren van de studenten te renderen. Dit wilde ik doen door de windrichtingen in pijlen te weergeven. De kleur van de pijl moet dan de oogkleur van de student representeren.

Ik heb een functie geschreven die de oogkleuren en windrichtingen weergeeft in de browser. De functie neemt 3 parameters, namelijk: de data, de oogkleur en de windrichting. De functie loopt over de data en maakt er objecten van. Voor elk object wordt een p element gemaakt en die wordt vervolgens in de div gestopt. De p element krijgt dan een style attribute met de oogkleur als kleur van de tekst. De p element krijgt daarna de windrichting als tekst.

```js
function renderData(data, key, text) {
    data.map(obj => {
        let div = document.querySelector('div')
        let p = document.createElement('p')
        div.appendChild(p)
        p.setAttribute('style', 'color: ' + obj[key])
        p.textContent = obj[text].toUpperCase()
    })  
}
```