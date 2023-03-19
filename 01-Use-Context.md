The useContext hook is a feature in React that allows functional components to consume and access data from a context without having to use prop drilling.
* To manage states we can use useState hook, however that's inside one component. 
* We can pass the state from one component to another using props though
* However to manage states globally so other components can access directly we need to use `useContext` hook  

Context is a way to pass data down the component tree without having to manually pass props to every level. With useContext, you can access the data stored in the context from any child component that subscribes to it.

Here's an example of how to use the useContext hook:

```js
import React, { useContext } from 'react';
import MyContext from './MyContext';

function MyComponent() {
  const myData = useContext(MyContext);

  return (
    <div>
      <p>{myData}</p>
    </div>
  );
}
```

In this example, MyContext is the context object created by the createContext function. The useContext hook takes in the context object and returns its value. This value can then be used within the component.

When the data in the context is updated, any component that is subscribed to it using the useContext hook will automatically re-render with the new data.

Using the useContext hook can make your code cleaner and easier to read by avoiding prop drilling and reducing the need for intermediate components to pass data.




## Example
Sure! Here's an example of how you can use the useContext hook in a real-world scenario:

Let's say you're building an e-commerce website that sells different types of products. You want to keep track of the user's shopping cart across different pages of the website, so you decide to use a context object to store the cart data.

```js
// ShoppingCartContext.js
import React, { createContext, useState } from 'react';

export const ShoppingCartContext = createContext();

export const ShoppingCartProvider = ({ children }) => {
  const [cart, setCart] = useState([]);

  const addToCart = (product) => {
    setCart([...cart, product]);
  };

  return (
    <ShoppingCartContext.Provider value={{ cart, addToCart }}>
      {children}
    </ShoppingCartContext.Provider>
  );
};
```

In this example, we're using the createContext function to create a new context object called ShoppingCartContext. We're also creating a ShoppingCartProvider component that wraps our entire app and provides the cart data and an addToCart function to all child components that subscribe to this context.

To use this context in a child component, we can use the useContext hook:

```js
// Product.js
import React, { useContext } from 'react';
import { ShoppingCartContext } from './ShoppingCartContext';

function Product({ name, price, id }) {
  const { addToCart } = useContext(ShoppingCartContext);

  return (
    <div>
      <h3>{name}</h3>
      <p>${price}</p>
      <button onClick={() => addToCart({ name, price, id })}>Add to cart</button>
    </div>
  );
}

```

In this example, we're using the useContext hook to access the addToCart function from the ShoppingCartContext. When the user clicks the "Add to cart" button, we call this function and pass in the product details.

By using the useContext hook, we can easily access and modify the shopping cart data from any component in our app without having to pass it down through multiple levels of props.