`useCallback` is a hook that returns a memoized version of a callback function. 
* This memoized function only changes if any of its dependencies have changed.
* It's similar to the useMemo hook, but the key difference is that 
* useMemo returns a `memoized value`, while useCallback returns a `memoized function`.
* Both these hooks help optimize app performance by preventing unnecessary re-rendering. 
* They are particularly useful when dealing with components that rely on reference equality of functions.

## The problem
We will observe the Todos component is re rendered if we click on the counter
* There's no relation of the counter with the Todos component
* However since both the things are part of the same component
* For counter state change, it will re render the Todos also which is unnecessary
```js
import { useState } from "react";

const Todos = ({ todos, addTodo }) => {
  console.log("Child render");

  return (
    <>
      <h2>My Todos</h2>
      {todos.map((todo, index) => {
        return <p key={index}>{todo + index}</p>;
      })}
      <button onClick={addTodo}>Add Todo</button>
    </>
  );
};

const UseCallBackDemo = () => {
  const [count, setCount] = useState(0);
  const [todos, setTodos] = useState([]);

  const increment = () => {
    setCount(count + 1);
  };

  const addTodos = () => {
    setTodos((prev) => [...prev, "New Entry"]);
  };

  return (
    <>
      <Todos todos={todos} addTodo={addTodos} />

      <hr />

      <div>
        <h2>Count : {count}</h2>
        <button onClick={increment}>+</button>
      </div>
    </>
  );
};

export default UseCallBackDemo;
```

