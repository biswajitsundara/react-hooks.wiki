React Hooks are simple JavaScript functions that we can use to isolate the reusable part from a functional component. 
* Hooks can be stateful and can manage side-effects. 
* React provides a bunch of standard in-built hooks
* E.g `useState` - To manage states. Returns a stateful value and an updater function to update it.

## Rules for Hooks
* Must be written inside function component
* Must be imported to the component
* Must be called at the top level of the component (not in loops, nested functions)
* Can not be conditional (we can't write hooks inside if else block)
* Call hooks inside react functions (not in java script functions)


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