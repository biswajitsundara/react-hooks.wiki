The `useEffect` hook allows us to perform side effects in the functional components.
* Side effects refer to any operation that affects something outside of the component's scope
* Such as fetching data from an API, updating the document title, or setting up event listeners. 
* The useEffect hook takes two arguments: `a callback function` and `an array` of dependencies.
* The callback function will be executed after the component has rendered, and it will be re-executed whenever any of the dependencies change.
* If we pass an empty array as the second argument, the effect will only be executed once, when the component mounts.

## Example
Here's an example of how you can use the useEffect hook to fetch data from an API and update the component's state:
* In App.jsx just render the component
* Here the `fetchPosts` function hits the API and fetches the data
* In the useEffect we can't use `await` directly or add `async` to useEffect function
* So we will have to create another async function inside useEffect that will get the data and set the state.
* We're also passing an empty array as the second argument to the useEffect hook to ensure that the effect is only executed once, when the component mounts.

```js
//MyComponent.jsx
import React, { useState, useEffect } from "react";
import { fetchPosts } from "./api.js";

function MyComponent() {
  const [data, setData] = useState([]);

  useEffect(() => {
    async function getData() {
      const data = await fetchPosts();
      setData(data);
    }

    getData();
  }, []);

  if (!data) {
    return <div>Loading...</div>;
  }

  return (
    <div>
      {data.map((item) => (
        <div key={item.id}>{JSON.stringify(item)}</div>
      ))}
    </div>
  );
}

export default MyComponent;
```

```js
//api.js
export async function fetchPosts() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts");
  const data = await response.json();
  return data;
}
```