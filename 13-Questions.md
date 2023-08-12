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
* **componentDidMount** -
  * To perform some action once the component is mounted. 
  * useEffect with empty dependency does the same by ensuring it run only once after the initial render.
```js
useEffect(() => {
  // Code to run after the component mounts
}, []);
```
* **componentDidUpdate** 
  * To perform some action when component updates. 
  * useEffect with dependency array containing the states, prop values to track does the same. 
  * It runs whenever any of the dependencies change.
```js
useEffect(() => {
  // Code to run whenever the component updates
}, [dependency1, dependency2]);
```
* **componentWillUnmount** 
  * To cleanup resources or perform actions before component unmounts. 
  * We can return a cleanup function from useEffect to do the same.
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
### 5. List down the differences between `useContext` & `useReducer` hook?
`useContext` is primarily for sharing values between components, while `useReducer` is for structured state management with well-defined actions and transitions. 

* **Purpose:** 
  * The useContext hook is used to access context values provided by context provider higher up in the component tree. 
  * useReducer is used to manage the states where we have complex states & state transitions.
* **Usage:** 
  * useContext is used to avoid prop drilling. We can access shared values without passing them explicitly through props. 
  * useReducer is used when state transitions follow a pattern and involve multiple actions.
* **Example:** 
  * useContext useful when we have data/state that needs to be accessed by multiple components. 
  * useReducer commonly used in managing forms, modals, state that has distinct actions associated with it.
* **State Management:** 
  * useContext doesn't handle state management, it's only for sharing the values. 
  * useReducer is specifically designed to manage states & state transitions.
* **Complexity:** 
  * The useContext is relatively simpler and suitable to access shared values. 
  * useReducer is a structured way to manage states and may be overkill for simple usecases.
* **Data Handling:** 
  * useContext is suitable for simple data sharining like user, theme etc. 
  * useReducer is suitable for complex data manipulation & state transitions etc.
* **Component Re-Renders:** 
  * useContext doesn't control re renders when the context value changes. 
  * useReducer has a control over the re renders by returning new state, dispatch function.
* **Scalability:** 
  * useReducer is more scalable due to it's structured way of handling data compared to useContext.

### 6. List out the hooks used for optimization?
* **useMemo** - Memoize the result of a computation. Prevents expensive recalculations until the dependencies change.
* **useCallback** - Memoize the functions and ensures they are not recreated on each render unless their dependencies change.


### 7. What do you mean by custom hooks and when to use it?
Custom hooks are reusable functions in react designed to perform a specific task.
* The naming convention starts with `use` e.g useWindowSize, useLocalStorage, useFetch
* The benefits are - Abstraction, Reusability, Separation of concerns, Testing
* When to use custom hook - Sharable logic, duplication of codes, 
* complex state logic(give it to hook and keep the component lighter), side effects (fetching from API etc)

### 8. When we use custom hook will the state of the custom hook be shared between components?
No, the state of a custom hook is not shared between components. 
* Each component that uses a custom hook gets its own instance of the state managed by that hook. 
* Custom hooks are designed to encapsulate logic and state within a single component, 
* and the state within a custom hook is local to that specific component instance.

### 9. How can we use useEffect to call the loading function just once?
To call the loading function once using useEffect, we need to pass empty dependency array.
```js
useEffect(() => {
    // This function will be called only once after the component is mounted
    console.log('Component mounted');

    //Loading function

    return () => {
      console.log('Component unmounted');
    };
  }, []); // Empty dependency array indicates "run once after mount"
```

### 10. List down the difference between `useState` vs `useRef` hook
* **Purpose** 
  * useState is used to manage states. When state changes component re-renders. 
  * useRef is used to access persisting values across renders and doesn't trigger any re-render.
* **Type**
  * useState returns an array of current state value, and a function to update it
  * useRef returns a mutable ref object of `.current` property
* **Re Renders** 
  * Changing the state in useState triggers re-render
  * changing the refs .current doesn't trigger re render
* **Scope** 
  * both scope & refs are scoped to the component and persist across re renders.
* **UseCase** 
   * useState is suitable for managing dynamic data that affects re-rendering like user inputs 
   * useRef is suitable accessing & manipulating DOM elements.

