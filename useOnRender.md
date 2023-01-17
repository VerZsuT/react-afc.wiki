```ts
export function useOnRender(callback: () => void): void
```

Accepts a function without arguments.

Calls it immediately and before each render.

```jsx
import { useEffect as reactUseEffect } from 'react'
import { afc, useOnRender } from 'react-afc'

import { anyCommonHook } from './hooks'

function Component(props) {
  useOnRender(() => {
    reactUseEffect(/*...*/)
    anyCommonHook()
  })

  return () => {/*...*/}
}

export default afc(Component)
```