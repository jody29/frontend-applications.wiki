## Sass installeren
Kan handig zijn als je voor bedrijf een website bouwt die een stylesheet hebben.
```bash
$ npm i -d sass
```

## Spread operator
`...rest` <br/>
Werkt niet op oude apparaten, is namelijk een redelijk nieuwe functie. <br/>
Is een object met attributen, kan van alles aan meegegeven worden.

```jsx
const Title = (name, ...rest) => {
  return (
    <div>
     <h1 {...rest}>{name}</h1>
    </div>

 )
}

<Title name='test' color='#000000' stroke='2px solid black'/> // je kunt nu alles meegeven aan de spread operator, hier wordt nu bijvoorbeeld de color en de stroke meegegeven
``` 

## useState
useState is voor een state van een pagina. Wordt vooral gebruikt voor visuele aanpassingen van een pagina. Is een functie die een huidige kleur state mee krijgt van een element en een update mee krijgt.

## Context.provider

### useContext