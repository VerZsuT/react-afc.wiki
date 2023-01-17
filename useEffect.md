```ts
export function useEffect(callback: React.EffectCallback, deps?: () => React.DependencyList): void
```

Analog `React.useEffect(callback, deps())`

```jsx
import { afc, useEffect } from 'react-afc'

function Component(props) {
  let dependency = 0

  useEffect(() => {
    // any actions
  }, () => [dependency])

  return () => {/*...*/}
}

export default afc(Component)
```