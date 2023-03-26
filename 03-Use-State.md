useState is a built-in hook that allows you to add state to a functional component.
* Prior to the introduction of hooks, class components were used to manage state
* but functional components were stateless. 
* With useState, functional components can now maintain and update state.
* The useState hook takes an initial state value as its argument and returns an array with two elements: the current state value, and a function to update that state. 
* You can use this function to update the state and trigger a re-render of the component.

## Basic Example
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