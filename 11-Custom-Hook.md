React allows to create custom hooks and reuse the same like in built hooks
* The custom hook name must start with the word `use`
* For example `useCustomHookName` the word use signals to react that this is a hook
* We can use in built hooks like useState, useEffect inside custom hook
* This helps in code reusability, separating concerns.

## 1. Local Storage Example
Let's create a custom hook to store data in local storage.

```js
import { useState } from "react";

const useLocalStorage = (key, initalValue) => {
  const storedValue = localStorage.getItem(key);
  const initial = storedValue ? JSON.parse(storedValue) : initalValue;

  const [value, setValue] = useState(initial);

  const updateLocalStorage = (newValue) => {
    setValue(newValue);
    localStorage.setItem(key, JSON.stringify(newValue));
  };

  return [value, updateLocalStorage];
};

export default useLocalStorage;

``` 
The component

```js
import React from "react";
import useLocalStorage from "./useLocalStorage";

const DemoComponent = () => {
  const [name, setName] = useLocalStorage("userName", "");

  const handleChange = (e) => {
    setName(e.target.value);
  };
  return (
    <div>
      <p>Hello {name || "Guest"}</p>
      <input type="text" value={name} onChange={handleChange} />
    </div>
  );
};

export default DemoComponent;
```