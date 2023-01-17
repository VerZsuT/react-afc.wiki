```ts
export function useState<T>(initial: T): [{ val: T }, (value: T) => void]
```

Accepts a initial state.

When value is changed, the component is updated.

```jsx
import { afc, useState } from 'react-afc'

function Component(props) {
  const [count, setCount] = useState(0)

  function onCountInput(event) {
    setCount(+event.target.value)
  }

  function onButtonClick() {
    setCount(count.val + 1)
  }

  return () => <>
    <p>Count: {count.val}</p>
    <input value={count.val} onChange={onCountInput}/>
    <button onClick={onButtonClick}>
      count++
    </button>
  </>
}

export default afc(Component)
```