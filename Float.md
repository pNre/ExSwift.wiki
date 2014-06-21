# Contents
* Instance methods
  - [`abs`](#abs)
  - [`sqrt`](#sqrt)
  - [`floor`](#floor)
  - [`ceil`](#ceil)
  - [`round`](#round)
  - [`digits`](#digits)
* Class methods
  - [`random`](#random)

#Instance methods
### `abs`

* `abs () -> Float`

> Equivalent to `fabsf(self)`.

***

### `sqrt`

* `sqrt () -> Float`

> Equivalent to `sqrtf(self)`.

***

### `floor`

* `floor () -> Float`

> Equivalent to `floorf(self)`.

***

### `ceil`

* `ceil () -> Float`

> Equivalent to `ceilf(self)`.

***

### `round`

* `round () -> Float`

> Equivalent to `roundf(self)`.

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