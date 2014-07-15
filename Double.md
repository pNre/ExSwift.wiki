# Contents
* Instance methods
  - [`abs`](#abs)
  - [`sqrt`](#sqrt)
  - [`floor`](#floor)
  - [`ceil`](#ceil)
  - [`round`](#round)
* Class methods
  - [`random`](#random)

#Instance methods
### `abs`

* `abs () -> Double`

> Equivalent to `fabs(self)`.

***

### `sqrt`

* `sqrt () -> Double`

> Equivalent to `sqrt(self)`.

***

### `floor`

* `floor () -> Double`

> Equivalent to `floor(self)`.

***

### `ceil`

* `ceil () -> Double`

> Equivalent to `ceil(self)`.

***

### `round`

* `round () -> Double`

> Equivalent to `round(self)`.

#Class methods

### `random`

* `random(min: Double = 0, max: Double) -> Double `

> Returns a random `Double` between `min` and `max` (inclusive).

#### Example

```swift
Double.random(min: 5, max: 10)
// → 5.302852
```
