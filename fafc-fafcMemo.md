
```ts
export function fafc<P>(constructor: FAFC<P>): React.FC<P>
export function fafcMemo<P>(constructor: FAFC<P>): ReturnType<React.memo>
type FastProps<P> = { val: P }
```

Accepts a _constructor function_, which should return the usual _component function_.

Returns the wrapped component. Not add an extra node to the virtual DOM.

_Faster then `afc/afcMemo`_

```jsx
import { fafc } from 'react-afc'

function Component(props) {
  // constructor logic

  // IMPORTANT:
  // const { name } = props.val

  return () => {/*...*/}
}

export default fafc(Component)
```