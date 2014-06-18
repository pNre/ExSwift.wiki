# Contents
* Instance methods
  - [`abs`](#abs)
  - [`sqrt`](#sqrt)
  - [`digits`](#digits)
* Class methods
  - [`random`](#random)

#Instance methods
### `abs`

* `abs () -> Float`

> Absolute value of `self`.

#### Example

```swift
let f = -10.0
f.abs()
// → 10.0
```

***

### `sqrt`

* `sqrt () -> Float`

> Squared root of `self`.

#### Example

```swift
let f = 9.0
f.sqrt()
// → 3
```

***

### `digits`

* `digits () -> (integerPart: Int[], fractionalPart: Int[])`

> Returns couple of `Int[]`: integer and fractional part of `self`.

#### Example

```swift
let f = 3.120
f.digits()
// → ([3], [1, 1, 9, ...])
```

#Class methods

### `random`

* `random(min: Float = 0, max: Float) -> Float`

> Returns a random `Float` between `min` and `max` (inclusive).

#### Example

```swift
Float.random(min: 5, max: 10)
// → 5.302852
```