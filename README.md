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

## 3 - useContext

React Context is a way to control state globally

### 3.1 - The problem
We have many nested component, the componet stack from top to bottom, and we pass the props through each nested component. Without context we have to do so even though Component 2 doest need props

```typescript
import { useState } from 'react';

function Component1() {
  const [user, setUser] = useState("Linus");

  return (
    <>
      <h1>{`Hello ${user}!`}</h1>
      <Component2 user={user} />
    </>
  );
}

function Component2({ user }) {
  return (
    <>
      <h1>Component 2</h1>
      <Component3 user={user} />
    </>
  );
}

function Component3({ user }) {
  return (
    <>
      <h1>Component 3</h1>
      <h2>{`Hello ${user} again!`}</h2>
    </>
  );
}
```

### 3.2 - The Solution

```typescript
import { useState, createContext, useContext } from 'react';

const UserContext = createContext();

function Component1() {
  const [user, setUser] = useState("Linus");

  return (
    <UserContext.Provider value={user}>
      <h1>{`Hello ${user}!`}</h1>
      <Component2 />
    </UserContext.Provider>
  );
}

function Component2() {
  return (
    <>
      <h1>Component 2</h1>
      <Component3 />
    </>
  );
}

function Component3() {
  const user = useContext(UserContext);

  return (
    <>
      <h1>Component 3</h1>
      <h2>{`Hello ${user} again!`}</h2>
    </>
  );
}
```

we use the Context Provider to component that need to recieve props.

## 4 - useRef
* useRef hook allows to persist value between renders
* useRef hook can store mutable value that does not cause re-render
* useRef is often use to access DOM element

```typescript
import { useEffect, useRef, useState } from "react";
import "./App.css";

function App() {
  const [inputValue, setInputValue] = useState("");
  const previousInputValue = useRef("");

  useEffect(() => {
    previousInputValue.current = inputValue;
  }, [inputValue]);
  return (
    <>
      <input
        type="text"
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
      />
      <h2>Current Value: {inputValue}</h2>
      <h2>Previous Value: {previousInputValue.current}</h2>
    </>
  );
}

export default App;

```

## 5 - useReducer
We use useReducer to keep track multiple states that rely on complex logic

* Syntax
```
useReducer(reducer, initialState, init)
```

* Example
```Typescript
import { useReducer } from 'react';

const initialScore = [
  {
    id: 1,
    score: 0,
    name: "John",
  },
  {
    id: 2,
    score: 0,
    name: "Sally",
  },
];

const reducer = (state, action) => {
  switch (action.type) {
    case "INCREASE":
      return state.map((player) => {
        if (player.id === action.id) {
          return { ...player, score: player.score + 1 };
        } else {
          return player;
        }
      });
    default:
      return state;
  }
};

function Score() {
  const [score, dispatch] = useReducer(reducer, initialScore);

  const handleIncrease = (player) => {
    dispatch({ type: "INCREASE", id: player.id });
  };

  return (
    <>
      {score.map((player) => (
        <div key={player.id}>
          <label>
            <input
              type="button"
              onClick={() => handleIncrease(player)}
              value={player.name}
            />
            {player.score}
          </label>
        </div>
      ))}
    </>
  );
}
```

## 6 - useCallback
* We use useCallback hook to memorize the function
* Memorize the function means caching the result of the function
* The useCallback only execute if the dependent value change

**Syntax**
```typescript
useCallback(callback, dependencies)
```

* Example
```typescript
import React, { useCallback, useState } from "react"

const Button = React.memo(({ onClick, text }) => {
  console.log(`Child ${text} button rendered`);
  return <button onClick={onClick}>{text}</button>
})

function App() {
  const [count1, setCount1] = useState(0);
  const [count2, setCount2] = useState(0);

  const handleClick1 = useCallback(() => {
    setCount1(count1 + 1);
  }, [count1]);

  const handleClick2 = () => {
    setCount2(count2 + 1);
  };

  alert("Parent rendered");

  return (
    <div>
      <h2>Without useCallback:</h2>
      <p>Count 1: {count1}</p>
      <p>Count 2: {count2}</p>
      <Button onClick={handleClick1} text="Button 1" />
      <Button onClick={handleClick2} text="Button 2" />
    </div>
  )
}
export default App

```

## 7 - useMemo

* Example
```typescript
import { useMemo, useState } from "react";

const expensiveCalculation = (num) => {
  console.log("Calculating...");
  for (let i = 0; i < 1000000000; i++) {
    num += 1;
  }
  return num;
};

function App() {
  const [count, setCount] = useState(0);
  const [todos, setTodos] = useState([""]);
  const calculation = useMemo(() => expensiveCalculation(count), [count]);

  const increment = () => {
    setCount((c) => c + 1);
  };

  const addTodo = () => {
    setTodos((t) => [...t, "New Todo"]);
  };
  return (
    <div>
      <div>
        <h2>My Todos</h2>
        {todos.map((todo, index) => {
          return <p key={index}>{todo}</p>;
        })}
        <button onClick={addTodo}>Add Todo</button>
      </div>
      <hr />
      <div>
        Count: {count}
        <button onClick={increment}>+</button>
        <h2>Expensive Calculation</h2>
        {calculation}
        <p>
          Note that this example executes the expensive function also when you
          click on the Add Todo button.
        </p>
      </div>
    </div>
  );
}

export default App;

```