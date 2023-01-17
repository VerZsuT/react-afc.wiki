```ts
export function pafc(constructor: PAFC): React.FC<P>
export function fafcMemo(constructor: PAFC): ReturnType<React.memo>
```

Accepts a _constructor function_, which should return the usual _component function_.

Returns the wrapped component. Not add an extra node to the virtual DOM.

_Does not accept or transmit props._

```jsx
import { pafc } from 'react-afc'

function Component() {
  // constructor logic

  return () => {/*...*/}
}

export default pafc(Component)
```