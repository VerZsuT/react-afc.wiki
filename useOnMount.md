```ts
export function useOnMount(callback: () => void): void
```

Accepts a function without arguments.

Calls it when the component was mounted.

_The same as `React.useEffect(callback, [])`_

```jsx
import { afc, useOnMount } from 'react-afc'

function Component(props) {
  useOnMount(() => {
    document.addEventListener(/*...*/)
  })

  return () => (/*...*/)
}

export default afc(Component)
```