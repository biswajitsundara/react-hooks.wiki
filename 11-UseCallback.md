`useCallback` is a hook that returns a memoized version of a callback function. 
* This memoized function only changes if any of its dependencies have changed.
* It's similar to the useMemo hook, but the key difference is that 
* useMemo returns a `memoized value`, while useCallback returns a `memoized function`.
* Both these hooks help optimize app performance by preventing unnecessary re-rendering. 
* They are particularly useful when dealing with components that rely on reference equality of functions.

## The problem
We have a Counter component that takes a value, increment function, children as props. 
* When the "Increment" button is clicked, the corresponding value is incremented. 
* We will observe the Counter component is called twice if we click any one Age /Salary button
* Since the increment functions (incrementAge, incrementSalary) are created new each time App renders
* The functions are passed as props to `Counter` means that every time App re-renders, the increment functions get recreated.
* This leads to unnecessary re-renders of the `Counter` component, even if its value prop hasn't changed. 
* This is due to referential equality. For example in javascript `a= function(){x=5}` & `b= function(){x=5}` are not the same.
```js
import React, { useState, useCallback } from "react";

const Counter = React.memo(({ value, increment, children }) => {
  console.log("Rendering Counter For " + children);
  return (
    <div>
      <h2>{value}</h2>
      <button onClick={increment}>{children}</button>
    </div>
  );
});

const UseCallBackHook = () => {
  const [age, setAge] = useState(0);
  const [salary, setSalary] = useState(0);

  const incrementAge = () => {
    setAge(age + 1);
  };

  const incrementSalary = () => {
    setSalary(salary + 1);
  };

  return (
    <div>
      <Counter value={age} increment={incrementAge}>
        Age +
      </Counter>
      <Counter value={salary} increment={incrementSalary}>
        Salary +
      </Counter>
    </div>
  );
};

export default UseCallBackHook;
```
## The Solution
The solution is we will have to tell react if the value prop hasn`t changed, don't renew the old functions.

```js
import React, { useState, useCallback } from "react";

const Counter = React.memo(({ value, increment, children }) => {
  console.log("Rendering Counter For " + children);
  return (
    <div>
      <h2>{value}</h2>
      <button onClick={increment}>{children}</button>
    </div>
  );
});

const UseCallBackHook = () => {
  const [age, setAge] = useState(0);
  const [salary, setSalary] = useState(0);

    const incrementAge = useCallback(() => {
      setAge(age + 1);
    }, [age]);

    const incrementSalary = useCallback(() => {
      setSalary(salary + 1);
    }, [salary]);

  return (
    <div>
      <Counter value={age} increment={incrementAge}>
        Age +
      </Counter>
      <Counter value={salary} increment={incrementSalary}>
        Salary +
      </Counter>
    </div>
  );
};

export default UseCallBackHook;
```

