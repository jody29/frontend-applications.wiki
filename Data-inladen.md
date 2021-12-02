Voor mijn applicatie heb ik 2 datasets nodig, namelijk een topojson bestand van alle gemeentes in Nederland en een json bestand met de vaccinatiegraden per gemeenten. 

Omdat ik een CORS error krijg op moment dat ik de data extern laad als API, heb ik ervoor gekozen om zelf een json bestandje te maken en daar de data in te plakken. Dit json bestand haal ik daarna op.

```js
import { json } from "d3-fetch"
import { useEffect, useState } from "react"

let input = '../data/covid.json'

export const useVaccin = () => {
    const [data, setData] = useState(null)

    useEffect(() => {
        json(input).then(data => data.json())
        .then(data => {
            setData(data)
        })
    }, [])

    return data
}
```

Helaas lukte het niet met een d3.json functie, omdat ik een error kreeg dat er een unexpected symbol was aangetroffen in mijn json bestand. Daarom heb ik er voor gekozen om de data te importeren en vervolgens in een context provider te zetten. Hierdoor zou ik de data op alle pagina's die onder de children vallen van de context provider kunnen importeren en gebruiken.

```js
import { createContext, useEffect, useState } from "react";
import covidData from '../data/covid.json'

const VaccinContext = createContext(null)

export const VaccinProvider = ({ children }) => {
    const [data, setData] = useState(null)
    useEffect(() => {
        setData(covidData)
    }, [])

    return (
        <VaccinContext.Provider value={data}>{children}</VaccinContext.Provider>
    )
}

export default VaccinContext
```

```js
import { useContext } from "react"
import VaccinContext from "../providers/VaccinContext"

const Data = () => {
    const json = useContext(VaccinContext)

    const data = json ? json.reduce((arr, obj) => {
        arr.push({ percentage: obj.Vaccination_coverage_completed, region: obj.Region_name })
        return arr
    }, []) : 'Loading...'

    return <h1>{JSON.stringify(data, null, 3)}</h1>
}

export default Data
```
Nu ik de vaccinatie data heb weten in te laden, was het tijd om de topojson bestand in te laden en om te zetten in een geojson bestand.
Dit heb ik gedaan door een object mee te geven aan de setData. Dit object heeft dan weer een covid object en een town object. Vervolgens laad ik deze data weer in een ander bestand en zet de topojson om naar geojson door middel van een topojson.feature functie. Uiteindelijk werkte deze gehele methode niet voor mij, omdat ik nu constant een ternary operator moest neerzetten om te kijken of een variabel wel data heeft voordat ik er bijvoorbeeld over heen map.
```js
import { createContext, useEffect, useState } from "react";
import covidData from '../data/covid.json'
import townData from '../data/gemeenten.json'

const VaccinContext = createContext(null)

export const VaccinProvider = ({ children }) => {
    const [data, setData] = useState(null)
    useEffect(() => {
        setData({ covid: covidData, town: townData })
    }, [])

    return (
        <VaccinContext.Provider value={data}>{children}</VaccinContext.Provider>
    )
}

export default VaccinContext
```

```js
const json = useContext(VaccinContext)

const vaccinData = json ? json.covid : 'loading..'
const townGeo = json ? json.town : 'loading..'

const gmGeo = topojson.feature(
    townGeo,
    townGeo.objects.gm_features
).features
```
Uiteindelijk heb ik ervoor gekozen om de data op te splitsen over 2 hooks. Hierdoor wordt de code korter en overzichtelijker. Nu is de default useState null en in de useEffect wordt de data pas toegevoegd. Deze hooks kan ik nu exporteren en vervolgens importeren in een ander bestand waar ik de data wil gaan gebruiken.

```js
import { useEffect, useState } from "react"
import covidData from '../data/covid.json' // importing the covid.json file as covidData

export const useData = () => {
    const [data, setData] = useState(null) // create state with data as variable which is null as default

    useEffect(() => {
        setData(covidData) // set the covid.json file as data
    }, [])

    return data
}
```
```js
import { useEffect, useState } from "react";
import * as topojson from 'topojson-client'
import townData from '../data/gemeenten.json'

export const useWorldData = () => {
    const [data, setData] = useState(null) // create state with the topojson as data. Default value is null

    useEffect(() => {
        setData(topojson.feature(townData, townData.objects.gm_features)) // Set the feature list of the topojson file as data
    }, [])

    return data
}
```
