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