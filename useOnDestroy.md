```ts
export function useOnDestroy(callback: () => void): void
```

Accepts a function without arguments.

Calls it when the component was unmounted.

_The same as `React.useEffect(() => callback, [])`_

```jsx
import { afc, useOnDestroy } from 'react-afc'

function Component(props) {
  useOnDestroy(() => {
    document.removeEventListener(/*...*/)
  })

  return () => {/*...*/}
}

export default afc(Component)
```