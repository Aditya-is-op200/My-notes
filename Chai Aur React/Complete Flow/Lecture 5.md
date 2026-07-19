# The problem that exists which is solved by React . Observe 

![[Pasted image 20260628010240.png]]

#### We can see that even though counter updates the UI doesnt change . That is because the UI is not controlled by the user but by React.
### The above is the result of the code below. 

```js
import { useState } from 'react'
import reactLogo from './assets/react.svg'
import viteLogo from './assets/vite.svg'
import heroImg from './assets/hero.png'
import './App.css'

function App() {
  let counter = 15;

  const addValue = () => {
    console.log("value added", counter);
    counter = counter + 1;
  };

  return (
    <>
      <h1>Chai aur react</h1>
      <h2>Counter value: {counter}</h2>
      <button onClick={addValue}>Add value {counter}</button>
      <br />
      <button>Remove value {counter}</button>
      <p>footer: {counter}</p>
    </>
  );
}

export default App
```

---

# Hence we use Hooks ->

```js
import { useState } from 'react'
import './App.css'
function App() {
  const [counter, setCounter] = useState(15)
  const addValue = () => {
    if (counter < 20) {
      setCounter(counter + 1)
    } else {
      console.log("Counter cannot be greater than 20")
    }
  }
  const removeValue = () => {
    if (counter > 0) {
      setCounter(counter - 1)
    } else {
      console.log("Counter cannot be less than 0")
    }
  }
  return (
    <>
      <h1>Chai aur React</h1>
      <h2>Counter value: {counter}</h2>
      <button onClick={addValue}>
        Add Value
      </button>
      <br /><br />
      <button onClick={removeValue}>
        Remove Value
      </button>
      <p>Counter range: 0 - 20</p>
    </>
  )
}
export default App
```