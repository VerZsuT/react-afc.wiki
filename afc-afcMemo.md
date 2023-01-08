```ts
export function afc<P>(constructor: AFC<P>, options?: AFCOptions): React.FC<P>
export function afcMemo<P>(constructor: AFC<P>, options?: AFCOptions): ReturnType<React.memo>
```

Accepts a _constructor function_, which should return the usual _component function_.

Returns the wrapped component. Not add an extra node to the virtual DOM.

```jsx
import { afc } from 'react-afc'

function Component(props) {
  // constructor logic

  return () => (
    <div>example text</div>
  )
}

export default afc(Component)
```

If you have a problem with the visibility of previous props when they should no longer be,
then set the `lazyPropsUpdate` flag in `options`

```js
export default afc(Component, { lazyPropsUpdate: true }) 
```