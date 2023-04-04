React Hooks are simple JavaScript functions that we can use to isolate the reusable part from a functional component. 
* Hooks can be stateful and can manage side-effects. 
* React provides a bunch of standard in-built hooks
* E.g `useState` - To manage states. Returns a stateful value and an updater function to update it.
* Hooks are only available after version 16.8.0

## Rules for Hooks
* Hooks can only be used inside Functional Components, can't use Hooks inside class components.
* Must be imported to the component
* Don't call hooks inside nested functions, loops, conditions.
* Must be called at the top level of the component
* Can not be conditional (we can't write hooks inside if else block)
* Never call hooks from Regular Java Script functions, it should be called only from React Functional components.
* A hook can call another hook.

## Advantages
The functional component doesn't need to be compiled like Class so bundle size is less. 
* Also the this keyword is not required.
* Clean code
* Small bundle size (boosts performance)
* Easy to test
* Encapsulating side effects
* Reusability

## More about Hooks
* We can create our own custom hooks also.
* Usually hooks start with the prefix - use
* If we want to know all the available hooks console.log(React) 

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

## Commonly used React Hooks
* **useState**: Allows you to add state to functional components.
* **useEffect**: To perform side effects, such as fetching data, after a component has rendered.
* **useContext**: To consume context within a functional component.
* **useRef**: To create a mutable reference that can be accessed from within a functional component.
* **useReducer**: To manage complex state with actions and a reducer function, similar to Redux.
* **useCallback**: To memorize a function so it only changes if its dependencies change.
* **useMemo**: To memorize a value so it only changes if its dependencies change.
* **useLayoutEffect**: Similar to useEffect, but it runs synchronously after all DOM mutations have been applied.
* **useImperativeHandle**: To customize the instance value that is exposed to parent components when using the ref attribute with forwardRef.
* **useDebugValue**: Helps to display a label in React Dev tools for custom hooks.