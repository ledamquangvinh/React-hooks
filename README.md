# React-hooks
This repository is used to document knowledge and information about React Hooks

# 1 - useState
* useState is use to hold memory of a state which can be many thing for example: String, Boolean, Number, etc even Object. Its function can change the state its hold

## 1.1 - Import useState

```typescript
import { useState } from "react"
```

## 1.2 - Initialize useState
```typescript
import { useState } from "react"

function FavoriteColor() {
  const [color, setColor] = useState("red")
}
```

## 1.3 - Read State
```typescript
import { useState } from "react"

function FavoriteColor() {
  const [color, setColor] = useState("red");

  return <h1>My favorite color is {color}<h1>
}
```

## 1.4 - Update State
```typescript
import { useState } from "react"

function FavoriteColor() {
  const [color, setColor] = useState("red");

  return
  <>
    <h1>My favorite color is {color}</h1>
    <button type="button" onClick={() => setColor("blue")}></button>
  </button> 
}
```

## 1.5 - What can State hold
* State can hold and keep track different type like string, numbers, booleans, array or object even combination of all.

```typescript
import { useState } from 'react'
import './App.css'

function App() {
  const [brand, setBrand] = useState("Ford")
  const [model, setModel] = useState("Mustang");
  const [year, setYear] = useState("1964");
  const [color, setColor] = useState("red");

  return (
    <>
      <h1>My {brand}</h1>
      <p>
        It is a {color} {model} from {year}
      </p>

      <button type='button' onClick={() => setColor("blue")}>Click me</button> 
    </>
  )
}

export default App

```

example of state hold object
```typescript
import { useState } from 'react'
import './App.css'

function App() {
  const [car, setCar] = useState({
    brand: "Ford",
    model: "Mustang",
    year: "1964",
    color: "red"
  })

  return (
    <>
      <h1>My {car.brand}</h1>
      <p>
        It is a {car.color} {car.model} from {car.year}
      </p>
    </>
  )
}

export default App

```

* Update Objects and Arrays in State

```typescript
const updateColor = () => {
  setCar(previousState => {
    return { ...previousState, color: "blue"}
  })
}
```
