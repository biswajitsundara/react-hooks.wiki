The `useTransition()` hook lets us access concurrent mode features inside of the React component

* This is more of performance related hook
* This should be used when the component renders a huge set of data (lets say 10k employee data)

## The Problem
* Lets say we have 10k employee data that is rendering in our component
* We have an input box and if we type the first name, or last name then filtered data should display
* If we have huge data and cpu performance is not that great then we will notice lag.
* To simulate the scenario, go to your chrome browser dev tools -> performance tab -> settings (wheel icon)
* Select cpu = 6x slow down

## The solution
* The useTransition hook first completes the urgent task first and then the other task
* Here in this use case, we can clear the input box first then render the list of data
* Basically the useTransition hook returns array of two things - `[isPending, startTransition]`

```js
// data.json

[
    {"id":1, "first_name":"Mark","last_name":"Dawson"},
    {"id":1, "first_name":"Ram","last_name":"Kapoor"},
    {"id":1, "first_name":"Jag","last_name":"Singh"},
    {"id":1, "first_name":"Mahendar","last_name":"Pratap"},
    {"id":1, "first_name":"Raghav","last_name":"Pal"}

]
```

```js
//Name.js

import NAMES from "./data.json";
import { useState, useTransition } from "react";

export const Name = () => {
  const [query, setQuery] = useState('');
  const [inputValue, setInputValue] = useState('');
  const [isPending, startTransition] = useTransition();

  const changeHandler = (event) => {
    setInputValue(event.target.value);
    startTransition(()=> setQuery(event.target.value));
  };

  const filteredNames = NAMES.filter((item) => {
    return item.first_name.includes(query) || item.last_name.includes(query);
  });

  return (
    <div>
      <input type="text" value={inputValue} onChange={changeHandler} />
      {isPending && <p>updating list..</p>}
      {filteredNames.map((item) => (
        <p key={item.id}>
          {item.first_name} {item.last_name}
        </p>
      ))}
    </div>
  );
};
```