The `useEffect` hook allows us to perform side effects in the functional components.
* Side effects refer to any operation that affects something outside of the component's scope
* Such as fetching data from an API, updating the document title, or setting up event listeners. 
* The useEffect hook takes two arguments: `a callback function` and `an array` of dependencies.
* The callback function will be executed after the component has rendered, and it will be re-executed whenever any of the dependencies change.
* If we pass an empty array as the second argument, the effect will only be executed once, when the component mounts.
* In class component we had life cycle methods like componentDidMount, componentWillMount, componentDidUpdate, so useEffect can be considered as the combination of all those three life cycle methods.


## Syntax
The useEffect hook takes two arguments - callback function, array of dependencies
* The array of dependencies is optional, we can have only call back function also.
```js
    useEffect(callback_fn, array_of_dependecies);
    
    useEffect(()=>{}, [])

    useEffect(()=>{}) //valid
```

## Do you see the useEffect is loading twice?
* If you notice the useEffect is called twice as the component renders
* The reason is in the dev server React strict mode mounts the server twice
* This will not happen in production environment, it just happens in dev environment
* This is intentionally added by react team, and recommended not to switch off.
* For demo purpose we can comment and see. Go to `main.jsx` or `index.js` and have the below code

```js
ReactDOM.createRoot(document.getElementById('root')).render(
  <App />
  // <React.StrictMode>
  //   <App />
  // </React.StrictMode>,
)
```

## Basic Example
* As soon as the component loads it will print 'Component Mounted' in the console
* The logic is as the component renders the `useEffect` will be called/invoked once
* Now if we click the button, we will notice for every click the useEffect is called once
* The logic is for every state change inside a component, the useEffect will be called
* To summarize the useEffect is called at the `initial rendering`  & every `state change` in the component.
```js
import { React, useEffect, useState } from "react";

const BasicEffect = () => {
  const [count, setCounter] = useState(0);

  useEffect(() => {
    console.log("Component Mounted");
  });

  function updateCounter() {
    setCounter(count + 1);
  }

  return (
    <div>
      <h1>Button clicked {count} times</h1>
      <button onClick={updateCounter}>Click Me</button>
    </div>
  );
};

export default BasicEffect;
```

## Complex Example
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

## 1. Run useEffect only once
* If we want to execute useEffect only once when the component renders
* Then we will have to use the dependency array
* Keep the dependency array as empty `[]`, which means its not observing any state changes
```js
useEffect(() => {
    console.log("Component Mounted");
  },[]);
```

## 2. Run useEffect conditionally (for state changes)
* Lets say we have two states inside a component
* And we want to execute useEffect for a specific state change
* Then we need to mention the state in the dependency array
* Here the useEffect will be called once during the component load and then every time the `change name` button is clicked
* The useEffect will not be called when the `Change Count` button is clicked because the state `count` is not tied to the useEffect
* The state `data` is tied to the useEffect so every time it changes the useEffect will be called.

```js
import { React, useEffect, useState } from "react";

const BasicEffect = () => {
  const [count, setCounter] = useState(0);
  const [data, setData] = useState("Biswajit");

  useEffect(() => {
    console.log("Component Mounted");
  }, [data]);

  function updateCounter() {
    setCounter(count + 1);
  }

  function updateName() {
    data == "Biswajit" ? setData("Sundara") : setData("Biswajit");
  }

  return (
    <div>
      <h1>Button clicked {count} times</h1>
      <button onClick={updateCounter}>Change Count</button>
      <h1>Your name is {data}</h1>
      <button onClick={updateName}>Change Name</button>
    </div>
  );
};

export default BasicEffect;
``` 

### Real time Example
* Let's say that you want to clean up the effect and cancel the API request if the component unmounts before the request has completed. 
* In this example, we create an AbortController to be able to cancel the API request if the component unmounts before the request has completed.
* We pass the controller's signal to the fetch function to enable the cancellation.
* We also return a cleanup function from the effect that logs a message to the console and calls abort() on the controller to cancel the request.
* With this cleanup function in place, if the component unmounts before the request has completed, 
* The effect will be cleaned up and the request will be cancelled, preventing any potential memory leaks or other issues.

```js
import React, { useState, useEffect } from "react";

function MyComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    const abortController = new AbortController();

    fetch("https://jsonplaceholder.typicode.com/posts/1", {
      signal: abortController.signal,
    })
      .then((response) => response.json())
      .then((data) => setData(data))
      .catch((error) => {
        if (error.name === "AbortError") {
          console.log("Request aborted");
        } else {
          console.error(error);
        }
      });

    return () => {
      console.log("Cleaning up effect");
      abortController.abort();
    };
  }, []);

  if (!data) {
    return <div>Loading...</div>;
  }

  return (
    <div>
      <h1>{data.title}</h1>
      <p>{data.body}</p>
    </div>
  );
}

export default MyComponent;
```


***

# UseEffect with cleanup

### Why cleanup is needed?
Lets see why do we need a cleanup function. 
* The below code will run for infinity

```js
import { useEffect, useState } from "react";

const NeedForCleanup = () => {
  const [number, setNumber] = useState(0);

  useEffect(() => {
    console.log("effect");
    setInterval(() => {
      setNumber(number + 1);
    }, 1000);
  }, [number]);

  return <h1>{number}</h1>;
};

export default NeedForCleanup;
```
The better approach is to update using previous value. 
* However this is also not the best way.
* If we type something in the h1 after the number we can observe it's getting weird.

```js
  useEffect(() => {
    console.log("effect");
    setInterval(() => {
      setNumber((prev) => prev + 1);
    }, 1000);
  }, []);
```

### Using the cleanup 
* We can specify a cleanup function that will be called when the component unmounts 
* or when the effect is re-run due to a change in dependencies.
* The cleanup function is an optional second argument to the useEffect hook
* and it should be a function that returns nothing. 
* The purpose of this function is to clean up any resources that were created by the effect.
* It's important to note that if we don't provide a cleanup function, your effect will continue to run even after the component unmounts.
* This can lead to memory leaks and other issues, so it's important to always provide a cleanup function when using useEffect.


we can add cleanup to the same previous example
```js
useEffect(() => {
    console.log("effect");
    const interval = setInterval(() => {
      setNumber((prev) => prev + 1);
    }, 1000);

    return () => {
      clearInterval(interval);
    };
  }, []);
```

* We can observe from the below example, cleanup runs first the second time & then effect runs.

### Toggle Example
```js
import { React, useEffect, useState } from "react";

const CleanupToggle = () => {
  const [toggle, setToggle] = useState(false);

  function handleToggle() {
    toggle === true ? setToggle(false) : setToggle(true);
    console.log(toggle);
  }

  useEffect(() => {
    // This is the effect function
    console.log("Effect ran");

    // This is the cleanup function
    return () => {
      console.log("Cleanup function is being executed");
      console.log("Cleanup ran");
      console.log("Cleanup completed");
    };
  }, [toggle]);

  return (
    <div>
      <h1>
        I am <span>{toggle ? "Married" : "UnMarried"}</span>
      </h1>
      <button onClick={() => handleToggle()}>Click me</button>
    </div>
  );
};

export default CleanupToggle;
```


***
# Primitives vs Nonprimitives

### Primitive data types
* When we use primitive data types like number, string, boolean etc in the dependency array then it will work correctly.
* The reason is javascript handles it as pass by value. 

```js
import { useEffect, useState } from "react";

const PrimitiveCounter = () => {
  const [count, setCount] = useState(0);
  const [count1, setCount1] = useState(0);

  useEffect(() => {
    console.log(count);
  }, [count]);

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Click Me</button>
      <p>Count: {count1}</p>
      <button onClick={() => setCount1(count1 + 1)}>Click Me Second</button>
    </>
  );
};

export default PrimitiveCounter;
```

### Non Primitive data types
* The useEffect will behave differently with non primitive data types like arrays or object
* It will run the use effect function even though there are no changes
* This is because the non primitive data types use values by reference logic.
* In the below example, once we set the name and click add the use effect will run once which is correct
* However without changing the name, it will run the useEffect every time we click on the select button

```js
import { useEffect, useState } from "react";

const NonPrimitive = () => {
  const [name, setName] = useState("");
  const [state, setState] = useState({
    name: "",
    selected: false,
  });

  useEffect(() => {
    console.log("The state has changed");
  }, [state]);

  const handleAddName = () => {
    setState((prev) => ({ ...prev, name }));
  };

  const handleSelect = () => {
    setState((prev) => ({ ...prev, selected: true }));
  };

  return (
    <>
      <p>{JSON.stringify(state)}</p>
      <input type="text" onChange={(e) => setName(e.target.value)} />
      <button onClick={handleAddName}>Add Name</button>
      <button onClick={handleSelect}>Select</button>
    </>
  );
};

export default NonPrimitive;
```

### The solution
We can solve the problem we observe with non primitive data types in different ways

**Using useMemo Hook** 
* Using useMemo we can memorize the data and then use that variable in useEffect
* If the object has more fields also, it will track only the changes to name & selected as we have specified that in useMemo
```js
const user = useMemo(
    () => ({
      name: state.name,
      selected: state.selected,
    }),
    [state.name, state.selected]
  );

  useEffect(() => {
    console.log("The state has changed");
  }, [user]);
```

**Specifying variables directly**
* Instead of adding the object as dependency, we can specify every individual variable directly.

```js
 useEffect(() => {
    console.log("The state has changed");
  }, [state.name, state.selected]);
```


# Summary
* First the component gets rendered and then the `useEffect` runs
* The useEffect runs on each render (if dependency is not provided)
* If we provide dependency then it runs once at the beginning and then only when the dependency changes.
* if we want to run only once, then provide empty array in the dependency.
