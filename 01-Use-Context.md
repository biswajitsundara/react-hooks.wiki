The useContext hook is a feature in React that allows functional components to consume and access data from a context without having to use prop drilling.
* To manage states we can use `useState` hook, however that's inside one component. 
* We can pass the state from one component to another using `props` though
* However to manage states globally so other components can access directly we need to use `useContext` hook  
* Context is a way to pass data down the component tree without having to manually pass props to every level. 
* With `useContext`, you can access the data stored in the context from any child component that subscribes to it.

## Basic Example
In the below example component A is the parent of B, B is the parent of C and so on. 
* So whatever we want to pass from one component to another component we will have to pass through the intermediate components
* This is called prop drilling
* If we want to pass some data from component A to component D directly then it's not possible
<pre>
     Component A
          |
          V
     Component B
          |
          v
     Component C
          |
          v
     Component D
</pre>

```js
//ChildA.jsx
import React from 'react';
import { ChildB } from './ChildB';

export function ChildA() {
  return (
      <ChildB />
  );
}
```

```js
//ChildB.jsx
import React from 'react';
import { ChildC } from './ChildC';

export function ChildB() {
  return (
      <ChildC />
  );
}
```

```js
//ChildC.jsx
import React, { useContext } from "react";
import { data1Context, data2Context } from "../../App";

export function ChildC() {
  const myName = useContext(data1Context);
  const myAge = useContext(data2Context);

  return (
    <div>
      <h1>My name is {myName} & my age is {myAge}</h1>
    </div>
  );
}
```

```js
//App.jsx
import { createContext } from "react";
import { ChildA } from "./usecontext/basic/ChildA";

const data1Context = createContext();
const data2Context = createContext();

function App() {
  const name = "Biswajit";
  const age = "36";


  return (
    <div className="App">
      <data1Context.Provider value={name}>
        <data2Context.Provider value={age}>
          <ChildA />
        </data2Context.Provider>
      </data1Context.Provider>
    </div>
  );
}

export default App;
export {data1Context,data2Context}
```

* In this example, data1Context, data2Context are the context objects created by the `createContext` function. 
* The `useContext` hook takes in the context object and returns its value. This value can then be used within the component.
* When the data in the context is updated, any component that is subscribed to it using the useContext hook will automatically re-render with the new data.
* Using the useContext hook can make your code cleaner and easier to read by avoiding prop drilling and reducing the need for intermediate components to pass data.




## Shopping Cart Example

Let's say we are building an e-commerce website that sells different types of products. 
* We want to keep track of the user's shopping cart across different pages of the website
* So we decide to use a context object to store the cart data.


```js
// ShoppingCartContext.jsx
import React, { createContext, useState } from 'react';

export const ShoppingCartContext = createContext();

export const ShoppingCartProvider = ({ children }) => {
  const [cart, setCart] = useState([]);

  const removeFromCart = (product) => {
    const filteredCart = cart.filter((item) => item.id !== product.id);
    setCart([...filteredCart]);
  };

  const addToCart = (product) => {
    setCart([...cart, product]);
  };

  return (
    <ShoppingCartContext.Provider value={{ cart, addToCart, removeFromCart }}>
      {children}
    </ShoppingCartContext.Provider>
  );
};
```

```js
// Products.jsx
import React from "react";
import Product from "./Product";

const products = [
  { id: 1, name: "Milk", price: 10 },
  { id: 2, name: "Bread", price: 20 },
  { id: 3, name: "Coke", price: 30 },
];

function Products() {
  return (
    <div>
      <h2>Products</h2>
      <div className="cardcontainer">
        {products.map((product) => (
          <Product key={product.id} product={product} />
        ))}
      </div>
    </div>
  );
}

export default Products;
```

```js
//Product.jsx
import React, { useContext } from "react";
import { ShoppingCartContext } from "./ShoppingCartContext";
import './Shopping.css';

function Product({ product }) {
  const { addToCart } = useContext(ShoppingCartContext);

  return (
    <div className="card">
      <h3 className="card-title">{product.name}</h3>
      <p className="card-body">${product.price}</p>
      <button className= "card-footer" onClick={() => addToCart(product)}>Add to cart</button>
    </div>
  );
}

export default Product;
```

```js
//Cart.jsx
import React, { useContext } from 'react';
import { ShoppingCartContext } from './ShoppingCartContext';

function Cart() {
  const { cart, removeFromCart } = useContext(ShoppingCartContext);

  return (
    <div>
      <h2>Cart</h2>
      {cart.map((product) => (
        <div key={product.id}>
          <p>{product.name}</p>
          <button onClick={() => removeFromCart(product)}>Remove</button>
        </div>
      ))}
    </div>
  );
}

export default Cart;
```

```css
//Shopping.css
.card {
  font-family: "Roboto", sans-serif;
  width: 200px;
  height: 150px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
  padding: 5px;
  padding-top: 20px;
}

.cardcontainer {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

```

```css
//App.css
.content {
  display: flex;
  justify-content: center;
  gap: 20px;
}
```

```js
import { ShoppingCartProvider } from './usecontext/shopping/ShoppingCartContext';
import Products from './usecontext/shopping/Products';
import Cart from './usecontext/shopping/Cart';
import './App.css';

function App() {
  return (
    <ShoppingCartProvider>
      <div className="App">
        <h1>My Shopping Cart</h1>
        <div className="content">
        <Products />
        <Cart />
        </div>
      </div>
    </ShoppingCartProvider>
  );
}

export default App;
```

* We're using the `createContext` function to create a new context object called `ShoppingCartContext`. 
* We're using the `useContext` hook to access the `addToCart` function from the `ShoppingCartContext`. 
* When the user clicks the "Add to cart" button, we call this function and pass in the product details.
* By using the useContext hook, we can easily access and modify the shopping cart data from any component in our app without having to pass it down through multiple levels of props.