## Voordelen van React.js

### Snelheid van proces
Verschillende developers kunnen individuele onderdelen maken en elke verandering zal niet de logic van de applicatie aanpassen. Hierdoor is het development proces veel sneller.

### Flexibiliteit
Vergeleken met andere frameworks, is React veel makkelijker te begrijpen en erg flexibel vanwege de modulaire structuur. Deze flexibiliteit bespaart een hoop geld en tijd.

### Performance
De core van de framework biedt een virtuele DOM programma en server-side rendering, waardoor complexe applicaties erg snel kunnen runnen.

### Usability
Het gebruiken van React is erg makkelijk als je de basis van javascript onder de knie hebt.

## JSX
JSX staat voor Javascript XML. JSX zorgt ervoor dat je HTML kan schrijven in React. Het maakt het ook makkelijker om HTML te schrijven en toe te voegen in React. Je bent niet verplicht om JSX te gebruiken, maar het maakt het wel veel makkelijker om React applicaties te schrijven.

JSX is eigenlijk het zelfde als HTML, alleen kun je hier variabelen en functies toevoegen. Dit doe je doormiddel van curly brackets

```js
const name = 'jody'

return <h1>{name}</h1> // renderd jody
```

## Components
Wanneer je een React component aanmaak, dan moet de component naam met hoofdletter beginnen.

### Class components
Een class component moet de `extends React.Component` statement bevatten. Deze statement creëert een afstammeling van React.Component en geeft je component toegang tot de functies van React.Component. Het Component moet ook een `render()` bevatten. Deze methode geeft HTML terug.

```js
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>
  }
}
```

### Function Component
Een function component geeft ook HTML terug en gedraagt zich hetzelfde als een Class component, maar een function component kan worden geschreven met veel minder code, zijn veel makkelijker te begrijpen en hebben eigenlijk altijd wel het voorkeur.

```js
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}
```

**bronnen** <br/>
React Tutorial. (z.d.). W3Schools. Geraadpleegd op 2 december 2021, van https://www.w3schools.com/react/

