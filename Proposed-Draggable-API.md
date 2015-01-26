#### Draggable
- container `<frame>`
- horizontal `<bool>`
- vertical `<bool>`
- decelerating `<bool>`
- deceleratingOptions `<{friction:n, tolerance:n}>`
- bounces `<bool>`
- bouncesOptions `<{friction:n, tension:n, tolerance:n}>`
- velocity `<number:readonly>`
- speedX `<number>`
- speedY `<number>`
- updatePosition: `<function({x:n, y:n})>`
- directionalLock: `<bool>`
- directionalLockTreshold: `<{x:n, y:n}>`

#### Draggable Events:
- DragStart `(event, layer)`
- DragWillMove `(event, layer, {x:n, y:n})`
- DragDidMove `(event, layer, {x:n, y:n})`
- DragMove `(event, layer)` (same as DragDidMove for compat)
- DragEnd `(event, layer)`
- DidStartDecelerating `(event, layer)`
- DidEndDecelerating `(event, layer)`
- DidStartBounce `(event, layer)`
- DidEndBounce `(event, layer)`
- DidStartDirectionalLock `(event, layer, {x:bool, y:bool})`


ScrollComponent
	content <Layer>
	...

PagingComponent
	content <Layer>
	...


# Use Cases

- Click and DragStart get messed up
- [Another de]

