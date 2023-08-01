`useReducer` is a built-in React hook that provides a way to manage complex state logic in functional components.
* It is an alternative to `useState` hook
* When there are more states to manage inside a component, always go for `useReducer` hook
* Some developers have a thumb rule like if the state count goes beyond 3 -5 then switch to useReducer.

## The input
The `useReducer` hook takes two arguments

* **reducer (function)**: 
  * A reducer function that specifies how the state should be updated based on different action types. 
  * The reducer function takes two arguments: the `current state` and an `action object`, and it returns the updated state.

* **initialState (any)**: 
  * The initial state of the component.

```js
import { useReducer } from "react";

const [state, dispatch] = useReducer(FormReducer, INITIAL_STATE);
```

## The output
The `useReducer` hook returns an array with two elements

* **state**: 
  * The current state.

* **dispatch**: 
  * A function used to dispatch actions to update the state. 
  * When you call dispatch(action), the reducer function will be executed, 
  * and it will determine how to update the state based on the provided action.
```js
const [state, dispatch] = useReducer(FormReducer, INITIAL_STATE);

const handleChange = (e) => {
  dispatch({
     type: "CHANGE_INPUT",
     payload: { name: e.target.name, value: e.target.value },
  });
};
```

* The typical pattern for using useReducer involves defining a reducer function outside the component 
* and passing it as the first argument to useReducer. 
* The reducer function will switch based on the action type and return the updated state accordingly. 
* The dispatch function is then used to trigger state updates by providing different action objects.

