useState is a built-in hook that allows you to add state to a functional component.
* Prior to the introduction of hooks, class components were used to manage state
* but functional components were stateless. 
* With useState, functional components can now maintain and update state.
* The useState hook takes an initial state value as its argument and returns an array with two elements: the current state value, and a function to update that state. 
* You can use this function to update the state and trigger a re-render of the component.

## 1. Basic State Example
* Here we define a Counter component that uses the `useState` hook to keep track of the count. The initial state value is 0. 
* We use `setCount` to update the count when the user clicks the "Increment" button.
* The `handleIncrement` function is called when the button is clicked and updates the state.
* The value of count is displayed in the return statement using curly braces. 
* Every time `setCount` is called, the component is re-rendered with the new value of count.

```js
import React, { useState } from 'react';

function CounterComponent() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount(count + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>Increment</button>
    </div>
  );
}

export default CounterComponent
```

## 2. Use State With Previous State
* Here if we click on the `increment by Ten` button it will update the count to 1 Which is not correct
* However if we click on `Increment by 5` button it will update the count to 5 which is correct
* It uses the previous state value to calculate the new state value. 
* This is done by passing a function to `setCount` that takes the previous state value as an argument and returns the new state value. 
* The argument prevCount represents the previous state value, which we can use to calculate the new state value.
* Using the previous state value in this way ensures that we always update the state based on the most recent state value. 
* This can help avoid race conditions and other bugs that can occur when updating state asynchronously.

```js
import React, { useState } from "react";

function IncrementDecrement() {
  const [count, setCount] = useState(0);

  function incrementByFive() {
    for (let i = 0; i < 5; i++) {
      setCount((prevCount) => prevCount + 1);
    }
  }

  function incrementByTen() {
    for (let i = 0; i < 10; i++) {
      setCount(count + 1);
    }
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementByTen}>Increment By Ten</button>
      <button onClick={incrementByFive}>Increment By Five</button>
    </div>
  );
}

export default IncrementDecrement;
```