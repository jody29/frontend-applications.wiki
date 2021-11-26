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