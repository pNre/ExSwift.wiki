# Contents
* Instance methods
  - [`cast`](#cast)
  - [`flatten`](#flatten)

#Instance methods
### `cast`

* `cast <OutType> () -> OutType[]`

> Converts `self` (`NSArray`) to a swift array of `OutType` objects (`OutType[]`).

#### Example
*Pay attention: Any NSNumber is always converted to Bool, Int, Float, ...*
```swift
let array = ["A", 10, "B", "C", false]
array.cast() as Int[]
// → [10, 0]
```

***

### `flatten`

* `each (call: (T) -> ())`

> Flattens the nested `self` (`NSArray`) to a swift array of `OutType` objects (`OutType[]`).

#### Example

```swift
let array = [5, [6, ["A", 7]], 8]
array.flatten() as Int[]
// → [5, 6, 7, 8]
```
