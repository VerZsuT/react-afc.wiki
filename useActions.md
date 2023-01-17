```ts
export function useActions<T>(actions: T): T
```

Accepts a redux actions

Returns wrapped actions. They can be used without dispatcher.

```jsx
import { afc, useActions } from 'react-afc'
import { actions } from './store'

function Component(props) {
  const { changeCount } = useActions(actions)

  function setCountToFive() {
    changeCount(5)
  }

  return () => (
    <button onClick={setCountToFive}>
      Change count
    </button>
  )
}

export default afc(Component)
```