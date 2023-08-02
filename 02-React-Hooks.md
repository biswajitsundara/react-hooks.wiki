React Hooks are functions provided by React that allows us to isolate the reusable part from a functional component.  

* Hooks are only available after version 16.8.0
* It's implemented to solve problems that arise when using class components.
* Such as code duplication, complexity and difficulty in sharing stateful logic between components.
* It simplifies the code and makes it more readable and maintainable.
* Especially in cases where we have complex stateful logic or reusing logic between different components.
* Hooks can be stateful and can manage side-effects. 
* React provides a bunch of standard in-built hooks
* E.g `useState` - To manage states. Returns a stateful value and an updater function to update it.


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