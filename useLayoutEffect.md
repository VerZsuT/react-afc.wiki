```ts
export function useLayoutEffect(callback: React.EffectCallback, deps?: () => React.DependencyList): void
```

Analog `React.useLayoutEffect(callback, deps())`

```jsx
import { afc, useLayoutEffect } from 'react-afc'

function Component(props) {
  let dependency = 0

  useLayoutEffect(() => {
    // any actions
  }, () => [dependency])

  return () => {/*...*/}
}

export default afc(Component)
```