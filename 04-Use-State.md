useState is a built-in hook that allows you to add state to a functional component.
* Prior to the introduction of hooks, class components were used to manage state
* but functional components were stateless. 
* With useState, functional components can now maintain and update state.
* The useState hook takes an initial state value as its argument and returns an array with two elements: the current state value, and a function to update that state. 
* You can use this function to update the state and trigger a re-render of the component.

## How does it work?
The 'useState' hook returns two things
* It returns ['John Doe', f ]
* Means it returns the state and a function through which we can set the state.
* Here 'John Doe' is the initial value/ initial state.

```js
import React, {useState} from 'react';

const BasicState = () => {
  const name = useState("John Doe");
  console.log(name);

  return (
      <h1>{name[0]}</h1>
  );
};

export default BasicState;

```

```js
import React, { useState } from "react";

const BasicState = () => {
  const [name, setName] = useState("John Doe");

  return (
    <div>
      <h1>{name}</h1>
      <button onClick={() => setName("Biswajit Sundara")}>Change Name</button>
    </div>
  );
};

export default BasicState;
```

# 1. Basic State Example
* Here we define a Counter component that uses the `useState` hook to keep track of the count. The initial state value is 0. 
* We use `setCount` to update the count when the user clicks the "Increment" button.
* The `handleIncrement` function is called when the button is clicked and updates the state.
* The value of count is displayed in the return statement using curly braces. 
* Every time `setCount` is called, the component is re-rendered with the new value of count.

```js
import React, { useState } from 'react';

function CounterComponent() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount(count + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>Increment</button>
    </div>
  );
}

export default CounterComponent
```

# 2. Use State With Previous State

### The problem
* Let's say we have two buttons to increment a number state
* One button updates the number in async, means with a delay.
* Then updating the number directly will produce incorrect results.
* Click on the `Increment Async` and then quickly couple of times on `Increment`
* We will observe the number is incremented and then decremented
* Because the increment async has the reference to old number and it increments only that.
```js
import { useState } from "react";

const Problem = () => {
  const [count, setCount] = useState(0);

  const handleIncrement = () => {
    setCount(count + 1);
  };

  const handleIncrementAsync = () => {
    setTimeout(() => {
      setCount(count + 1);
    }, 2000);
  };

  return (
    <>
      <h1>{count}</h1>
      <button onClick={handleIncrement}>Increment</button>
      <button onClick={handleIncrementAsync}>Increment Async</button>
    </>
  );
};

export default Problem;
```

### The solution
* We need to use the previous state value to calculate the new state value. 
* This is done by passing a function to `setCount` that takes the previous state value as an argument and returns the new state value. 
* The argument `prevCount` represents the previous state value, which we can use to calculate the new state value.
* Using the previous state value in this way ensures that we always update the state based on the most recent state value. 
* This can help avoid race conditions and other bugs that can occur when updating state asynchronously.

```js
  const handleIncrement = () => {
    setCount((prevCount) => prevCount + 1);
  };

  const handleIncrementAsync = () => {
    setTimeout(() => {
      setCount((prevCount) => prevCount + 1);
    }, 2000);
  };
```

# 3. Use State with Objects
* If we want to manage an object state, we can pass an object as the initial state 
* and use the `setState` function to update individual properties of the object
* If we simply update `setPerson({name: 'Jane'})` then it will update the name field but remove the age property
* This happens because use state doesn't merge the properties automatically.
* So we use the spread operator `(...)` to create a copy of the person object and only update one property.
* E.g `setPerson({...person,name: 'Jane'})`
* We can have the initial state as empty object also `const [person, setPerson] = useState({ });`

```js
import React, { useState } from "react";

const StateWithObject = () => {
  const [person, setPerson] = useState({ name: "John", age: 30 });

  const nameHandler = () => {
    //setPerson({name: 'Jane'})
    setPerson({ ...person, name: "Jane" });
  };

  const ageHandler = () => {
    //setPerson({age: 22})
    setPerson({ ...person, age: 22 });
  };

  return (
    <div>
      <p>Name: {person.name}</p>
      <p>Age: {person.age}</p>
      <p>{JSON.stringify(person)}</p>
      <button onClick={ageHandler}>Update Age</button>
      <button onClick={nameHandler}>Update Name</button>
    </div>
  );
};

export default StateWithObject;
```
* It mostly depends on the use case to use an object or individual states.
* So instead of having both name & age in an object we can have them as individual states also
```js
const [name, setName] = useState('John Doe')
const [age, setAge] = useState(0)
```

### Form Example
Let's say we have a form with similar input elements, how can we handle using state objects.
* For simple forms with similar elements this is ok
* However for complex forms with different inputs and states, we need to use useReducer or redux tool kit
```js
import { useState } from "react";

const WithObject = () => {
  const [data, setData] = useState();

  const inputHandler = (e) => {
    console.log(e.target.value);
    setData((prev) => ({ ...prev, [e.target.name]: e.target.value }));
  };

  return (
    <>
      <p>{JSON.stringify(data)}</p>
      <form>
        <input
          type="text"
          name="name"
          onChange={inputHandler}
          placeholder="Enter Name"
        />
        <input
          type="text"
          name="username"
          onChange={inputHandler}
          placeholder="Enter User Name"
        />
        <input
          type="text"
          name="email"
          onChange={inputHandler}
          placeholder="Enter Email"
        />
        <input
          type="text"
          name="password"
          onChange={inputHandler}
          placeholder="Enter Password"
        />

        <button>Submit</button>
      </form>
    </>
  );
};

export default WithObject;
```


# 4. Use State with Array
* If we want to manage an array state, we can pass an array as the initial state and use the `setState` function to update the array.
* The initial state can be an empty array like `const [items, setItems] = useState([]);`
* If we set the state variable with only one value then it will override e.g `setItems(["grape"]);` will display only grape
* So we use the spread operator (...) to create a copy of the existing array and add a new item to the end of the array 
* e.g `setItems([...items, "grape"]);`


```js
import { useState } from "react";

const StateWithArray = () => {
  const [items, setItems] = useState(["bana", "mango", "apple"]);

  const addItem = () => {
    //setItems("grape");
    setItems([...items, "grape"]);
  };

  return (
    <div>
      <p>{items.toString()}</p>
      <button onClick={addItem}>Add Item</button>
    </div>
  );
};

export default StateWithArray;
```

# 5. Use State with Boolean types
Lets say we want to render a message component while loading and then when its loaded load the actual component.

```js
import React, {useState} from 'react';

const Loading = () => {

    const[isLoading, setLoading] = useState(true);

    return ( 
    <>
         <button onClick={()=>setLoading(!isLoading)}>Toggle Loading</button>
        { isLoading ? <h1>Loading..</h1> : <h1>Data loaded</h1> } 
    </>
    );
}
 
export default Loading;
```

<b> With Previous State </b>
* States are asynchronous so when we try to update the current state based on the previous state
* Then there's no guarantee that it will update states correctly.
* In the above example the current state depends on the previous state
* So its not recommended to handle this way, instead we need to grab the previous state and then return the current state.

```js
import React, {useState} from 'react';

const Loading = () => {

    const[isLoading, setLoading] = useState(true);

    return ( 
    <>
        <button onClick={()=> setLoading((prevState)=> ! prevState)}>Toggle Loading</button>
        { isLoading ? <h1>Loading..</h1> : <h1>Data loaded</h1> } 
    </>
    );
}
 
export default Loading;
```

# 6. Use State with Initial Value
* useState hook allows initial value/ state to be defined. 
* 4 - is the initial state, or the initial value of "count"
* count is the state variable
* setCount is the method to manipulate state
```js
const [count, setCount] = useState(4)  
```
* If we directly initialize the state, then every time the component is rendered it will initialize the value.
* E.g: refresh the page, you will see the count 4 is printed every time.
* If we wish to set the value only once, then we will have to use a method in useState()
```js
const [count, setCount ] = useState(()=> {
console.log('run a function');
return 4;
})
```

# 7. Undefined State Problem
Most of the times when we have undefined state and access to any value it will throw error and we will see a blank page.

### i) Accessing value from undefined state
**The problem**
```js
import { useState } from "react";

const Demo = () => {
  const [user, setUser] = useState();

  return (
    <>
      Username: <span>{user.name}</span>
    </>
  );
};

export default Demo;
```
**The Solution**
```js
//Use optional operator (recommended)
Username: <span>{user?.name}</span>

//We can add a condition also
Username: <span>{user && user.name}</span>
```

### ii) Define Blank State
We can define the blank states like useState('') for string, useState([]) for array and useState({}) for objects
* However there will still be problem for our example
* This will error for the images[1] property
```js
import { useState } from "react";

const DefineBlankState = () => {
  const [user, setUser] = useState({});

  return (
    <>
      Username: <span>{user.name}</span>
      Hobbies: <span>{user.images[1]}</span>
    </>
  );
};

export default DefineBlankState;
```
**The solution**
<br>The correct approach is the below for objects
```js

const DefineBlankState = () => {
  const [user, setUser] = useState({
    username: "",
    email: "",
    images: [],
  });
}
```
# 8. Working with derived state
Ideally we should use state management tools to manage derived states
* However if for something simple, we need to use `useState` we need to be cautious.
* Let's look into the example below, it will not update the quantity field once it's selected.
```js
import { useState } from "react";

const DerivedState = () => {
  const [products, setProducts] = useState([
    { id: 1, title: "black t shirt", quantity: 1 },
    { id: 2, title: "blue Jeans", quantity: 1 },
    { id: 3, title: "kurtas", quantity: 1 },
  ]);

  const [selectedProduct, setSelectedProduct] = useState();

  const selectProductHandler = (id) => {
    const product = products.find((p) => p.id == id);
    setSelectedProduct(product);
  };

  const incrementHandler = (id) => {
    setProducts((prev) => {
      return prev.map((product) => {
        if (product.id === id) {
          return { ...product, quantity: product.quantity + 1 };
        } else {
          return product;
        }
      });
    });
  };

  return (
    <>
      <p>
        {selectedProduct?.title} {selectedProduct?.quantity}
      </p>
      {products.map((product) => (
        <div key={product.id}>
          {product.title} {product.quantity}
          <button onClick={() => selectProductHandler(product.id)}>
            Choose
          </button>
          <button onClick={() => incrementHandler(product.id)}>+</button>
        </div>
      ))}
    </>
  );
};

export default DerivedState;
```
**The solution**
```js
import { useState } from "react";

const DerivedState = () => {
  const [products, setProducts] = useState([
    { id: 1, title: "black t shirt", quantity: 1 },
    { id: 2, title: "blue Jeans", quantity: 1 },
    { id: 3, title: "kurtas", quantity: 1 },
  ]);

  const [selectedId, setSelectedId] = useState();
  const selectedProduct = products.find((p) => p.id == selectedId);

  const selectProductHandler = (id) => {
    setSelectedId(id);
  };

  const incrementHandler = (id) => {
    setProducts((prev) => {
      return prev.map((product) => {
        if (product.id === id) {
          return { ...product, quantity: product.quantity + 1 };
        } else {
          return product;
        }
      });
    });
  };

  return (
    <>
      <p>
        {selectedProduct?.title} {selectedProduct?.quantity}
      </p>
      {products.map((product) => (
        <div key={product.id}>
          {product.title} {product.quantity}
          <button onClick={() => selectProductHandler(product.id)}>
            Choose
          </button>
          <button onClick={() => incrementHandler(product.id)}>+</button>
        </div>
      ))}
    </>
  );
};

export default DerivedState;

```

## Use State Rules
<b>useState inside blocks</b>
* useState can't be placed in any code blocks. It should be at the top without any logic over it.
* This can't be placed under control flow statements like ifElse, while/for loop etc
* For the below example, it will throw an error useState can't have conditions.
```js
// This is incorrect
if(true){
  useState()
}
```
<b>useState Execution</b>
* useState hook executes in the same order

```js
useState() -- executes first
useState()
useState() -- executes last
```