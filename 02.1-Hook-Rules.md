## Rules for Hooks
* Hooks can only be used inside Functional Components, can't use Hooks inside class components.
* Must be imported to the component
* Don't call hooks inside nested functions, loops, conditions.
* Must be called at the top level of the component
* Can not be conditional (we can't write hooks inside if else block)
* Never call hooks from Regular Java Script functions, it should be called only from React Functional components.
* A hook can call another hook.

## 1. Hooks must be inside component
The hooks must be defined inside the functional component

```js
//Correct
const MyComponent = () => {

  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }
  .....
}
```
```js
//Wrong
const [count, setCount] = useState(0); //can't be outside
const MyComponent = () => {

  function handleClick() {
    setCount(count + 1);
  }
  .....
}
```

## 2. Hooks must be imported
To use any react hooks we must import the hook to our component
```js
import React, { useState } from "react"; //Import is required

const BasicMemo = () => {
  const [count, setCount] = useState(0);
  function handleClick() {
    setCount(count + 1);
  }
  ....
}
```
 
## 3. Call hooks at the top level 
* Hooks must be called at the top level of a functional component
* Hooks should not be called inside loops, conditions, or nested functions.
* This ensures that the state is consistently updated across renders.
* If we don't define at the top level then it will break the call order
* When hooks are executed by react, it maintains a call order internally

```js
//Correct approach
function app(){
  const [data, setData] = useState(0);
  ---
  ---
}
```
```js
//Wrong
if(sal > 50){
const [data, setData] = useState(0);
}
```

```js
//Wrong
for(let i=0;i<num;i++){
const [data, setData] = useState(0);
}
```

```js
//Wrong (can't nest)
const testing=() =>{
  useEffect(()=>{
     console.log('render')
  });
}
```

## 4. Hooks are for functional component
* Use hooks only in functional components or custom hooks
* Hooks cannot be used in class components. 
* They can only be used in functional components or custom hooks.
```js
//Correct
function CartComponent{
 const [data, setData] = useState(0);
  ---
  ---
}
```

## 5. Call hooks inside react functions
* React hooks can only be called inside functional components or custom hooks in a React application. 
* They cannot be called inside regular JavaScript functions or outside of a React component.
* "inside React functions," means inside functional components that are defined using the function keyword or arrow functions
```js
//Correct
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={handleClick}>Click me</button>
    </div>
  );
}

//Wrong
function getCount(){
const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }
}
```

## 6. Hooks must start with `use`
* All the inbuilt react hooks start with `use`
* Name custom hooks with the "use" prefix
* To distinguish custom hooks from other functions, name them with the "use" prefix. 
* This is a convention that React follows to indicate that the function is a hook.
