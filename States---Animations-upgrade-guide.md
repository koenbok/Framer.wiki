# TL;DR

One breaking change:

```coffee
# Before
layer.states.current # or layer.states.state
layer.states.previous
# After
layer.states.current.name
layer.states.previews.name
```

# States

Properties of a state weren't exposed before, now they are through the `layer.states` object. Can also be modified after state creation.

API is backwards compatible, so what used to be functions on `layer.states` can't be used as state names now.

## Adding

Single state:
```coffee
# Before
layer.states.add "a",
  x: 100

# After
layer.states.a =
  x: 100
```

Multiple states:
```coffee
# Before
layer.states.add
  a:
    x: 100
  b:
    y: 200

# After
layer.states =
  a:
    x: 100
  b:
    y: 200
```

## Removing
Used to be a function, uses the a javascript operator [`delete`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete) now
```coffee
# Before
layer.states.remove "a"

# After
delete layer.states.a
```

## Switching
Was a function on `layer.states`, is now a function on `layer`.
### Without animation

```coffee
# Before
layer.states.switchInstant "a"

# After
layer.stateSwitch "a"
```

### With animation

```coffee
# Before
layer.states.switch "a"

# After
layer.animate "a"
```
More on `layer.animate` in the Animation section

## Cycling

### Through all states
```coffee
# Before
layer.states.next()

# After
layer.stateCycle()
```
### Through specific states
```coffee
# Before
layer.states.next("a","c")

# After
layer.stateCycle("a","c")
```

## Misc

### Events

### `stateNames`, `all` and `states`
Has moved to property on layer:
```coffee
# Before
layer.states.stateNames
layer.states.all
layer.states.states

# After
layer.stateNames
```

### `last`
```coffee
# Before
layer.states.last()

# After
layer.animate "previous"
```

### `animationOptions`
Used to only influence state animations, is now a property on layer and influences all animations on a layer.

```coffee
# Before
layer.states.animationOptions = 
  time: 0.5

# After
layer.animationOptions =
  time: 0.5
```

You can still add state specific animation options to a state:
```coffee
layer.states.a = 
  x: 100
  animationOptions:
    time: 0.5
```
This will influence the animation _to_ that state.

# Animations

## Properties
```coffee
# Before
layer.animate
  properties:
    x: 100

# After
layer.animate
  x: 100
```

## States
```coffee
# Before
layer.states.switch "a"

# After
layer.animate "a"
```

## Animation options
Every function that starts an animation takes an animation options object as last argument:
```coffee
# After
layerA.animate x: 100,
  curve: "spring"

layerA.animate "a",
  curve: "spring"

layerA.stateCycle "a", "b",
  curve: "spring"
```
For animating properties, you can also add a `options` key:
```coffee
# After
layerA.animate 
  x: 100
  options:
    curve: "spring"
```

# The `Animation` object

> TODO

# Undocumented features that you might have been using and were removed

### `animatingKeys`
Wasn't documented and used much, and will be removed:
```coffee
# Before
layer.states.animatingKeys()

# After
## Nothing. Removed.
```