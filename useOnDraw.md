```ts
export function useOnDraw(callback: () => void): void
```

Accepts a function without arguments.

Calls it when the component was drawn.

_The same as `React.useLayoutEffect(() => callback, [])`_

```jsx
import { afc, useOnDraw } from 'react-afc'

function Component(props) {
  useOnDraw(() => {
    document.addEventListener(/*...*/)
  })

  return () => (/*...*/)
}

export default afc(Component)
```