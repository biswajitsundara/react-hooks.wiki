useRef hook allows to create a mutable reference to a value that persists across component renders.
* This reference can be used to store and access values that are not intended to trigger a re-render when they change.
* Means it will not re-render the component when the value is updated.
* It can be used to access/manipulate a DOM element directly.

## Basics
The below code will print the inputRef  value as `{current: null}`
```js
import {React, useRef} from 'react';

const BasicUseRef = () => {
    const inputRef = useRef(null);
    console.log(inputRef);
    console.log(inputRef.current);
    
    return ( <div>
        <h1>Hello</h1>
    </div> );
}
 
export default BasicUseRef;
```
* If we update the initial value to something else 
```js
const inputRef = useRef('Hello');
//{current: Hello} will be printed in console.
```
* We can observe it's returning an object and the key is `current` that holds the value.
* So if we print `inputRef.current` that will print the current value stored in the reference.
* We can update the value using `inputRef.current = somevalue`

## DOM Update
Let's see how can we manipulate DOM element using useRef
* If we click on the Reset button then the cursor will go away from the inputbox
* So if we want to bring the focus back to the input box, we can do using useRef
* Also we can access the DOM value and manipulate it by changing the value, styling with a different color etc.
```js
import { React, useRef, useState } from "react";

const BasicUseRef = () => {
  const refElement = useRef("");
  const [name, setName] = useState("Biswajit");

  console.log(refElement);

  function resetFunction() {
    setName("");
    refElement.current.focus();
  }

  function formatInput(){
    const text = refElement.current.value;
    refElement.current.style.color = 'green';
    refElement.current.value = 'Mr '.concat(text);
  }

  return (
    <div>
      <input
        type="text"
        ref={refElement}
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <button onClick={resetFunction}>Reset</button>
      <button onClick={formatInput}>Format Input</button>
    </div>
  );
};

export default BasicUseRef;
```

## Note
* useRef is commonly used for managing focus or to store data that needs to persist across component renders, but shouldn't trigger a re-render. 
* It's important to note that while useRef allows you to store mutable data, it's not a replacement for state. 
* If the value you're storing should trigger a re-render when it changes, you should use state instead.
