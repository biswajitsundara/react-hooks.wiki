The React `useMemo` Hook returns a memoized/cached value. 

### 1. What is Memoization?
* Memoization is an optimization technique for accelerating computer programs by caching the results of heavy function calls and returning them when similar inputs are encountered repeatedly.

### 2. Why do we need Memoization in React?
* React re-renders components whenever their state changes.
* This re-rendering affects not only the main component but also its child components, causing potential performance issues.
* To optimize performance, React provides a feature called `memoization` or `caching` of expensive functions.

### 3. How to achieve Memoization in React?
* By using `useMemo` hook or `React.memo()`we can wrap a component to prevent unnecessary re-renders if its props remain the same.
* Memoization caches the result of an expensive function and returns the cached result when the same function is called again with the same inputs.
* When a component is wrapped with React.memo(), it performs a shallow comparison of the previous and new props. If the props haven't changed, the component won't re-render, thus improving performance.
* Memoization is particularly useful when dealing with computationally expensive calculations or when the component receives the same props frequently.
* By utilizing useMemo or React.memo(), we can make our React applications faster and more efficient by reducing unnecessary re-renders.


## 4. Problem
Whenever we type something in the text box we will notice
* That the expensive function is re-rendered.
* The reason is when we type in the textbox, it changes the state variable `text`
* And whenever state changes, react re renders components


```js
import { useState } from "react";

const MemoProblemDemo = () => {
  const [text, setText] = useState("");

  const expensiveFunction = () => {
    console.log("expensive function re rendered");
    let total = 0;
    for (let i = 0; i < 2000000000; i++) {
      total += 1;
    }
    return total;
  };

  const sum = expensiveFunction();
  console.log("component re rendered!");

  return (
    <div>
      <input
        type="text"
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a text"
      />
      <h3>{sum}</h3>
    </div>
  );
};

export default MemoProblemDemo;
```

## 5. Solution
To solve the problem we can cache the value using useMemo.
* It takes a call back function and dependency array.
* We have empty dependency array so it will run only once.
* Whenever the component re renders it will take the output from the memoized value.

```js
import { useMemo, useState } from "react";

const MemoSolutionDemo = () => {
  const [text, setText] = useState("");

  const expensiveFunction = () => {
    console.log("expensive function called");
    let total = 0;
    for (let i = 0; i < 20000000; i++) {
      total += 1;
    }
    return total;
  };

  const sum = useMemo(() => expensiveFunction(), []);
  console.log("component re rendered!");

  return (
    <div>
      <input
        type="text"
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a text"
      />
      <h3>{sum}</h3>
    </div>
  );
};

export default MemoSolutionDemo;
```

### Summary
* Think of memoization as caching a value so that it does not need to be recalculated. 
* The useMemo Hook only runs when one of its dependencies update.
* useMemo is a React hook that is used for optimizing the performance of a component
* The basic idea behind useMemo is to avoid expensive calculations or re-rendering of a component when it is not necessary.