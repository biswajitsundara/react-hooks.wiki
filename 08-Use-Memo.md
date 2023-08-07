The React `useMemo` Hook returns a memoized/cached value. 

# 1. Basics 

### What is Memoization?
* Memoization is an optimization technique for accelerating computer programs by caching the results of heavy function calls and returning them when similar inputs are encountered repeatedly.

### Why do we need Memoization in React?
* React re-renders components whenever their state changes.
* This re-rendering affects not only the main component but also its child components, causing potential performance issues.
* To optimize performance, React provides a feature called `memoization` or `caching` of expensive functions.

### How to achieve Memoization in React?
* By using `useMemo` hook or `React.memo()`we can wrap a component to prevent unnecessary re-renders if its props remain the same.
* Memoization caches the result of an expensive function and returns the cached result when the same function is called again with the same inputs.
* When a component is wrapped with React.memo(), it performs a shallow comparison of the previous and new props. If the props haven't changed, the component won't re-render, thus improving performance.
* Memoization is particularly useful when dealing with computationally expensive calculations or when the component receives the same props frequently.
* By utilizing useMemo or React.memo(), we can make our React applications faster and more efficient by reducing unnecessary re-renders.


# 2. UseMemo Demo

### Problem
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

### Solution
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

# 3. The Dependency Array
There will be situations we will have to run the expensive function also
* So we can have a state variable added to the dependency array.
* When the state changes, only that time the expensive function will be called.
* And the value will be cached.
```js
import { useMemo, useState } from "react";

const WithDependency = () => {
  const [text, setText] = useState("");
  const [number, setNumber] = useState(0);

  const expensiveFunction = (n) => {
    console.log("expensive function called");
    let total = 0;
    for (let i = 0; i < n; i++) {
      total += 1;
    }
    return total;
  };

  const sum = useMemo(() => expensiveFunction(number), [number]);
  console.log("component re rendered!");

  return (
    <div>
      <input
        type="text"
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a text"
      />

      <input
        type="number"
        onChange={(e) => setNumber(e.target.value)}
        value={number}
        placeholder="Enter a number"
      />
      <h3>{sum}</h3>
    </div>
  );
};

export default WithDependency;
```

# 4. Need for Object type states.
* In javascript objects are non primitive data types and they pass value by reference
* Means `{a:1} === {b:1}` will return false.
* So if we pass any object in the `useEffect` dependency array then it will consider there's a change and invoke it again and again
* In the below example, if we change the name then userType is actually not changed however it will consider it's changed and run the useEffect hook.

### The problem
```js
import { useEffect, useState } from "react";

const Problem = () => {
  const [name, setName] = useState("");
  const [age, setAge] = useState(null);
  const [country, setCountry] = useState("");

  const userType = {
    underAge: age < 18 ? true : false,
    citizen: country === "USA" ? true : false,
  };

  useEffect(() => {
    console.log("user type has change");
  }, [userType]);

  console.log("Component Re Rendered");

  return (
    <div>
      <input onChange={(e) => setName(e.target.value)} placeholder="new name" />
      <input onChange={(e) => setAge(e.target.value)} placeholder="new age" />
    </div>
  );
};

export default Problem;
```

### The solution
* Using useMemo we can cache the object and only when the dependency changes it will change the memoized value
* And also trigger the useEffect.

```js
import { useEffect, useState } from "react";

const Solution = () => {
  const [name, setName] = useState("");
  const [age, setAge] = useState(null);
  const [country, setCountry] = useState("");

  const userType = useMemo(
    () => ({
      underAge: age < 18 ? true : false,
      citizen: country === "USA" ? true : false,
    }),
    [age, country]
  );

  useEffect(() => {
    console.log("user type has change");
  }, [userType]);

  console.log("Component Re Rendered");

  return (
    <div>
      <input onChange={(e) => setName(e.target.value)} placeholder="new name" />
      <input onChange={(e) => setAge(e.target.value)} placeholder="new age" />
    </div>
  );
};

export default Solution;
```

# 5. React Memo
* The React.memo is the solution for expensive components.

### The Problem
```js
// ExpensiveComponent.jsx
import React from "react";

const ExpensiveComponent = () => {
  console.log("expensive component rendered");

  let total = 0;
  for (let j = 0; j < 1000000; j++) {
    total += j;
  }

  return <div>Expensive component</div>;
};

export default ExpensiveComponent;

//Parent.jsx
import ExpensiveComponent from "./ExpensiveComponent";
import { useState } from "react";

const ParentComponent = () => {
  const [text, setText] = useState("");
  console.log("Component Re rendered");

  return (
    <>
      <input
        type="text"
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a text"
      />
      <ExpensiveComponent/>
    </>
  );
};

export default ParentComponent;
```
### The Solution
```js
//ExpensiveComponentWithMemo.jsx
import React from 'react';

const ExpensiveComponentWithMemo = React.memo(() => {
  console.log('expensive component rendered');

  let total = 0;
  for (let j = 0; j < 1000000; j++) {
    total += j;
  }

  return <div>Expensive component</div>;
});

export default ExpensiveComponentWithMemo;


//ParentComponent.jsx
import ExpensiveComponentWithMemo from "./ExpensiveComponentWithMemo";
import { useState } from "react";

const ParentComponent = () => {
  const [text, setText] = useState("");
  console.log("Component Re rendered");

  return (
    <>
      <input
        type="text"
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter a text"
      />
      <ExpensiveComponentWithMemo />
    </>
  );
};

export default ParentComponent;
```

# 6. Alternate Approach
The memoization is useful however we shouldn't use it everywhere.
* Memoization stores the values in the memory
* So excessive usage of it will lead to memory and performance issue.
* We should find alternate ways to handle things and only if something is really expensive and we need to re-render sometimes then we should go for memoization.
* In the below example we have split the code and the `ExpensiveComponent` will render only once.

```js
import { useState } from "react";
import ExpensiveComponent from "./ExpensiveComponent";

const AltComponent = () => {
  const [backgroundColor, setBackgroundColor] = useState("");

  console.log("Component re rendered");

  return (
    <>
      <BgProvider>
        <ExpensiveComponent />
      </BgProvider>
    </>
  );
};

export default AltComponent;

const BgProvider = ({ children }) => {
  const [backgroundColor, setBackgroundColor] = useState("");

  return (
    <div style={{ backgroundColor }}>
      <input
        type="text"
        onChange={(e) => setBackgroundColor(e.target.value)}
        placeholder="enter a text"
      />
      {children}
    </div>
  );
};
```
* In the userType solution also, useMemo is not really required. 
* We can check directly in the useEffect hook.
* If it's a really large object then may be we can go with useMemo.
```js
useEffect(() => {
    console.log("user type has change");
  }, [userType.age, userType.citizen]);
```

# Summary
* Think of memoization as caching a value so that it does not need to be recalculated. 
* The useMemo Hook only runs when one of its dependencies update.
* useMemo is a React hook that is used for optimizing the performance of a component
* The basic idea behind useMemo is to avoid expensive calculations or re-rendering of a component when it is not necessary.