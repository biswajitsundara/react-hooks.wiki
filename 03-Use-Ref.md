useRef hook allows to create a mutable reference to a value that persists across component renders.
* This reference can be used to store and access values that are not intended to trigger a re-render when they change.
* Means it will not re-render the component when the value is updated.
* It can be used to access/manipulate a DOM element directly.

## What is it?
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


