```ts
export function useMemo<T>(factory: () => T, depsGetter: () => any[]): () => T
```

Creates a memoized value getter

```jsx
import { afc, useMemo, useReactive } from 'react-afc'
import OtherComponent from './OtherComponent'

function Component(props) {
  const state = useReactive({
    count: 0,
    mult: 0
  })

  const getResult = useMemo(
    () => ({ result: count * mult }),
    () => [state.count, state.mult]
  )

  return () => (
    <OtherComponent result={getResult()}/>
  )
}

export default afc(Component)
```