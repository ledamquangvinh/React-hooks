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


## 2 - useEffect
useEffect allow performing side effect of the component. Example of side effect are fetching data, directly updating the DOM, and timers.

```typescript
import { useState, useEffect } from 'react';
import { createRoot } from 'react-dom/client';

function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setTimeout(() => {
      setCount((count) => count + 1);
    }, 1000);
  });

  return <h1>I've rendered {count} times!</h1>;
}

export default Timer;
```

In this example we see that the count is keep counting after renders. To control the side effect run we will use the second parameter.

```typescript
useEffect(() => {

})
```

This runs on every render

```typescript
useEffect(() => {

}, [])
```

This runs only on first render by adding the []

* Now to solve the previous problem, that we want to run only one time after render

```typescript
import { useState, useEffect } from 'react';

function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setTimeout(() => {
      setCount((count) => count + 1);
    }, 1000);
  }, []); // <- add empty brackets here

  return <h1>I've rendered {count} times!</h1>;
}
```

* Here is an example of useEffect dependent on a variable

```typescript
import { useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [calculation, setCalculation] = useState(0);

  useEffect(() => {
    setCalculation(() => count * 2);
  }, [count]); // <- add the count variable here

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>+</button>
      <p>Calculation: {calculation}</p>
    </>
  );
}
```

* Effect cleanup

```typescript
import { useEffect, useState } from "react";
import "./App.css";

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    let timer = setTimeout(() => {
      setCount((count) => count + 1);
    }, 1000);

    return clearTimeout(timer);
  }, []);

  return (
    <>
      <h1>I've rendered {count} times!</h1>
    </>
  );
}

export default App;
```
