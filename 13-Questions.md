### 1. What are react hooks?
The hooks feature was introduced in React 16.8 which allowed the functional components to handle states and side effects etc. Earlier only class component had that feature. The built in hooks are - useState, useEffect, useContext, useReducer, useMemo etc.

### 2. List out the rules that apply utilizing hooks?
* **Call hooks at the top level only** - Top level of the functional component not inside loops, conditional blocks, nested functions.
* **Call hooks in the same Order** - The order in which you call hooks must be consistent between renders. This ensures that React maintains the correct state association with each hook call.
* **Call hooks from React functions only** -  should be used only in functional component/custom hook & not in regular JavaScript functions or classes.
* **Use hooks in functional components** - Hooks are designed to be used in functional components and not in class components. For that we can still use this.state, componentDidMount etc life cycle methods.
* **Use hooks for state and side effects** - Hooks are designed to manage state & side effects. For other requirements we can use React patterns.
* **Name custom hooks with "use" Prefix** -  If you create custom hooks, make sure to prefix their names with "use". 
* **Avoid Using Hooks in Loops and Conditions** - Hooks shouldn't be used loops and conditions as those may lead to unpredictable behavior and incorrect state updates.
* **Use ESLint plugin for hooks** - Consider using `eslint-plugin-react-hooks` to catch common mistakes and maintain consistency.
* **Mind dependencies in useEffect** - When using `useEffect` always provide a dependency array to control when it should run, and be cautious with empty dependency array as they can lead to unintended behavior.
* **Use Memoization where appropriate** - Use useMemo & useCallBack hooks to memoize values/functions to prevent unnecessary re renders and improve performance.
* **Understand functional update** - Pass a function to useState while updating the state from previous, this will help avoiding race conditions, stale state.
* **Don't mix hooks and classes** - In the same component avoid mixing class component features with hooks. If we are migrating from class to functional components then it has to be fully functional component

### 3. Which hook is used to implement life cycle methods in functional components?
The `useEffect` hook is used to implement the life cycle methods
* **componentDidMount** - To perform some action once the component is mounted. useEffect with empty dependency does the same by ensuring it run only once after the initial render.
```js
useEffect(() => {
  // Code to run after the component mounts
}, []);
```
* **componentDidUpdate** - To perform some action when component updates. useEffect with dependency array containing the states, prop values to track does the same. It runs whenever any of the dependencies change.
```js
useEffect(() => {
  // Code to run whenever the component updates
}, [dependency1, dependency2]);
```
* **componentWillUnmount** - To cleanup resources or perform actions before component unmounts. We can return a cleanup function from useEffect to do the same.
```js
useEffect(() => {
  // Code to run when the component mounts

  return () => {
    // Code to clean up before the component unmounts
  };
}, []);
```
 
### 4. What is the syntax of useState hook?
The syntax is as below
```js
import React, { useState } from 'react';
// const [stateVariable, setStateFunction] = useState(initialValue);
const [count, setCount] = useState(0); // Example usage
```

* list down the differences between useContext & useReducer hook
* List out the hooks used for optimization
* what do you mean by custom hooks and when to use it?
* Shared states between components utilizing the same hook
* how can I use react useEffect to call the loading function just once
* List down the difference between useState vs useRef hook