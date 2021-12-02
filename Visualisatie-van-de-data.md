## Renderen van kaart
Nu de data is ingeladen wil ik de data gaan visualizeren. Ik begin door een component Towns aan te maken. In deze component haal ik eerst de data uit de hooks binnen. Vervolgens check ik of de hooks wel data returnen. Als dit niet het geval is dan moet er een loading screen komen. Vervolgens filter ik de data op de geselecteerde leeftijdsgroep. Deze leeftijdsgroep definieer ik weer in een provider, maar hier kom ik later pas op terug als ik iets over het filter ga vertellen. Nadat de data is gefilterd maak ik een Map object aan. Dit maakt een key-value object aan en itereert erover op basis van welke het eerste erin is gestopt. Als laatste return ik een Marks component die ik ook data mee geef zodat het gebruikt kan worden in deze component.

```js
export const Towns = () => {
    const townData = useWorldData() // geojson file
    const data = useData() // vaccin data
    const {selectedAge} = useContext(AgeContext) // selected age which is selected in the Filter component
    const {setTown} = useContext(AgeContext) // function that sets the town
    const {setPercentage} = useContext(AgeContext) // function that sets the percentage of the selected town

    if (!townData || !data) { // Check if there is no data. If this is true then return a loading screen
        return <pre>Loading...</pre>
    }

    const filteredData = data.filter(d => d.Age_group === selectedAge) // only view the data of the selected age group

    const rowByTown = new Map() // create a new Map object and store it in variable

    filteredData.forEach(d => { // create a d for every object that filteredData has
        rowByTown.set(d.Region_code, d) // this will make a key-value Map which iterates in insertion order
    })

    const townClick = (e) => {
        setTown(e.target.getAttribute('data_region')) // when click on a town, set the name of the town in this variabel
        setPercentage(e.target.getAttribute('data_percentage')) // when click on a town, set the vaccination percentage in this variabel
    }

    return (
        <svg width={width} height={height}>
            <Marks
            townData={townData}
            rowByTown={rowByTown}
            colors={colors}
            townClick={townClick}
            />
        </svg>
    )
}
```
De Marks component is de component die de kaart uiteindelijk echt in elkaar gaat zetten. Ik definieer eerst een aantal variabelen, zoals de scale van de kaart en hoe deze geprojecteerd moet gaan worden. Doordat de scale van de kaart ervoor zorgt dat de kaart omhoog gaat, moet ik een transfrom gebruiken om de kaart uiteindelijk in beeld te houden. Anders zit de kaart ergens ver boven mijn view.<br/>

Vervolgens creëer ik de Marks component. Omdat ik hier verder geen functies meer in hoef te schrijven heb ik ervoor gekozen om de component gelijk iets te laten returnen, zodat ik gelijk JSX kan gaan schrijven. In de JSX maak ik een groep element aan. In dit groep element map ik over de geojson data. Voor elke feature wordt nu een path aangemaakt. 

```js
const scale = 7500

const projection = geoMercator().scale(scale) // projection for the map with the scale of the map
const path = geoPath(projection) // creates paths of the map 
const transform = `translate(${-scale/8.3}, ${scale + 590})` // due to the scale, the map has to be transformed

export const Marks = ({
    townData,
    rowByTown,
    colors,
    townClick
}) => (
    <g>
       {townData.features.map(feature => {

           const d = rowByTown.get(feature.properties.code) // d is the town code of the map
           const percentage = d.Vaccination_coverage_completed // get the vaccination percentage which corresponds with the current town
           
           return <path 
           transform={transform}
           className='gemeente' 
           data_region={d.Region_name} 
           data_percentage={d.Vaccination_coverage_completed}
           key={d.Region_name} 
           onClick={townClick} // when click on the path, then show the progres bar
           fill={color(percentage, colors)} // fill color is based on the vaccination percentage
           d={path(feature)} 
           />
       })}
    </g>
)
```
## Legenda toevoegen
Om te laten zien wat de kleuren op de kaart betekenen zal ik een legenda toevoegen. Ook hier komen er geen functies in het component en dus kan ik haakjes gebruiken in plaats van curly brackets na de arrow function. Ik maak dan een svg aan waar vervolgens loop over de kleuren die er zijn. Nu maak ik voor elke kleur die er is een g element aan in de svg. Deze g element bevat dan een rectangle die een kleur bevat en de text bevat de percentage die bij de kleur hoort. 

```js
import colors from './map'
import './legend.css'

export const Legend = () => (
    <svg width='150px' height='280px' className='legendSVG'>
        {colors.map((color, index) => { // map over all the colors and render a rectangle with text for every color
            return (
                <g key={color.value} className='legend'> 
                    <rect fill={color.color} y={color.value + (index * 30) -16} width='20px' height='20px'></rect>
                    <text x='40px' y={color.value + (index * 30)}>onder {color.value}%</text>
                </g>
            )
        })}
    </svg>
)
```

## Interactie toepassen
### context provider
Als filter wil ik dat de gebruiker kan kiezen welke leeftijdsgroep hij/zij wilt zien. Daarvoor moet ik eerst een provider aanmaken. In deze provider maak ik eerst een context aan. Deze kan de data opslaan en vervolgens kan de data worden geïmporteerd in de children van de provider. Ik maak ook een aantal states aan voor in de provider. De eerste is de geselecteerde leeftijdsgroep. Deze heeft een default waarde van 18+. Zo laat ik voor nu de leeftijdsgroep 18+ zien. Voor een procesbar wil ik ook de geselecteerde gemeente en zijn percentage kunnen opslaan. Deze heeft een default waarde van null.

```js
import { createContext, useState } from 'react'
import './filter.css'

export const AgeContext = createContext() // create context 

export function Provider({ children }) { // create provider component
    const [selectedAge, setAge] = useState('18+') // create context for the selectedAge with 18+ as default value
    const [selectedTown, setTown] = useState(null) // create context for the selectedTown with null as default value
    const [percentage, setPercentage] = useState(null) // create the percentage with null as default value
        
    return (
        <>
            <AgeContext.Provider value={{ selectedAge, setAge, selectedTown, setTown, percentage, setPercentage }}>
                {children}
            </AgeContext.Provider>
        </>
    )
}
```

### filter
Nu ik de context provider heb aangemaakt kan ik een filter gaan maken. Ik haal eerst de context provider binnen, zodat ik deze kan gebruiken.
Daarna maak ik een Filters component aan. Hier maak ik een variabel aan van setAge. Deze setAge is een functie die de waarde van selectedAge aanpast. Vervolgens maak ik een functie aan die geactiveerd wordt zodra de gebruiker op een button klikt. De functie kijkt eerst op welke button er wordt geklikt en kijkt wat daar de waarde van is (leeftijdsgroep). Vervolgens doe ik deze waarde in de setAge functie waardoor de selectedAge wordt aangepast naar de waarde van de geselecteerde button. Deze selectedAge gebruik ik dan weer in mijn Towns component die ik eerder heb laten zien.
```js
import { AgeContext } from "./provider"
import { useContext } from "react"

export const Filters = () => {
    const {setAge} = useContext(AgeContext) // use the AgeContext provider

    const ageClick = (e) => {
        let buttons = document.querySelectorAll('button') // select all elements with button tag
        let button = e.target // select the button that has been clicked

        for (let i = 0; i < buttons.length; i++) { // looop through the nodelist of buttons
            buttons[i].classList.remove('current') // deleeted the class current of all the buttons
        }

        setAge(e.target.value) // set the age of the button as the selectedAge
        button.classList.add('current') // selected button now gets the class current
        
    }

    return (
        <>
            <h3>Selecteer leeftijd</h3>
            <span className='filters'>
                <button value='12+' onClick={ageClick}>12+</button>
                <button value='12-17' onClick={ageClick}>12-17</button>
                <button value='18+' onClick={ageClick} className='current'>18+</button>
            </span>
        </>
    )
}
```
### progresie bar
Om de data op de kaart leesbaar te maken ga ik een progressie bar maken. Deze toont het percentage van de geselecteerde gemeente. Deze gemeente kun je kiezen door er op te klikken. Op moment dat je erop klikt wordt de townClick functie aangeroepen. Deze haalt 2 attributen uit de path element, namelijk de naam van de regio en de bijbehorende percentage. Deze attributen heb ik eerder in de Marks component toegevoegd aan het path element.
```js
const townClick = (e) => {
        setTown(e.target.getAttribute('data_region')) // when click on a town, set the name of the town in this variabel
        setPercentage(e.target.getAttribute('data_percentage')) // when click on a town, set the vaccination percentage in this variabel
    }
```
Nu ik een functie heb die de data uit een aangeklikte path kan halen heb, ga ik de progressie bar maken. Eerst haal ik de geselecteerde gemeente en bijbehorende percentage op uit de context provider. Daarna kijk ik met een if statement of deze wel data bevat, als dit niet het geval is dan moet er een loading screen komen. Vervolgens return ik een div element met daarin een h3 element die de naam van de gemeente krijgt. Daaronder komt een p element die de bijbehorende percentage krijgt. Vervolgens maak ik een svg aan met daarin een groep element. Deze groep element bevat dan 2 rectangles. De eerste rectangle is als achtergrond en krijgt een standaard kleur. De tweede rectangle is de opvulling. Deze krijgt de kleur van de percentage mee. Ook de breedte van deze rectangle is op basis van de percentage.
```js
import { useContext } from "react"
import { AgeContext } from "./provider"
import color from "../helpers/checkPercentage.js";
import colors from "./map";
import './progres.css'

export const Progres = () => { // Progress bar component
    const {selectedTown} = useContext(AgeContext) // selected town (when clicking on a town on the map)
    const {percentage} = useContext(AgeContext) // percentage that belongs to the selected town

    if (!selectedTown || !percentage) { // if there isn't any town/percentage data, then return nothing
        return ''
    }

    return (
        <>
        <div className='progres'>
        <h3>{selectedTown}</h3> 
        <p>{percentage}%</p>
        <svg>
            <g>
                <rect height='50px' width='300px' fill='dimgray'></rect>
                <rect height='50px' width={(percentage * 300) / 100} fill={color(percentage, colors)}></rect>
            </g>
        </svg>
        </div>
        </>
    )
}
```




