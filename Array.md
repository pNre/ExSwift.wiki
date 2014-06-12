## Contents
* [Instance methods](instance-methods)


***


## Instance methods
### `first ()`
> If `self` contains at least one element (`count > 0`), returns its first element (`self[0]`).

#### Signatures
* `first () -> Element?`

#### Example
##### Non empty array
```
let array = [1, 2, 3, 4, 5]
array.first()!
// → 1
```

##### Empty array
```
let array: Int[] = []
array.first()
// → nil
```


***


### `last ()`
> If `self` contains at least one element (`count > 0`), returns its last element (`self[count - 1]`).

#### Signatures
* `last () -> Element?`

#### Examples
##### Non empty array
```
let array = [1, 2, 3, 4, 5]
array.last()!
// → 5
```

##### Empty array
```
let array: Int[] = []
array.last()
// → nil
```

***

### `get (n)`
##### If `n` is `Int`
> If `n` is positive and `self` contains at least `n` elements, returns the `n-th` element.<br>
> If `n` is positive and `self` contains `n > count > 0` elements, returns the `n % count` element.<br>
> If `n` is negative, returns the `abs(n)-th` element counting from the end where `-1` is the last element.

##### If `r` is `Range<Int>`
> Returns a subarray of `self` containing the elements in the range `r`.

#### Signatures
* `get (n: Int) -> Element?`
* `get (r: Range<Int>) -> Array`

#### Examples
Considering `let array = [1, 2, 3, 4]`

##### `n: Int`, `n > 0`
```
array.get(2)!
// → 3
```

##### `n: Int`, `n > count > 0`
```
array.get(4)!
// → 1
```

##### `n: Int`, `n < 0`
```
array.get(-1)!
// → 4
```

##### `r: Range<Int>`
```
array.get(0..2)!
// → [1, 2]
```

***

### `at (indexes...)`
> Maps each index in `indexes` to its value in `self`.

#### Signature
* `at (indexes: Int...) -> Array`

#### Example
```
let array = ["A", "B", "C", "D"]
array.at(0, 2)
// → ["A", "C"]
```

***

### `take (n)`
> Returns the first `n` elements of `self`.

#### Signature
* `take (n: Int) -> Array`

#### Example
```
let array = ["A", "B", "C", "D"]
array.take(2)
// → ["A", "B"]
```

***

### `tail (n)`
> Returns the last `n` elements of `self`.

#### Signature
* `tail (n: Int) -> Array`

#### Example
```
let array = ["A", "B", "C", "D"]
array.tail(2)
// → ["C", "D"]
```

***

### `skip (n)`
> Returns the subsequence `n..(count - n)` of `self`.

#### Signature
* `skip (n: Int) -> Array`

#### Example
```
let array = ["A", "B", "C", "D"]
array.skip(1)
// → ["B", "C", "D"]
```

***

### `contains (items...)`
> Returns `true` if `self` contains `items`, `false` otherwise.

#### Signature
* `contains <T: Equatable> (item: T...) -> Bool`

#### Example
```
let array = ["A", "B", "C", "D"]
array.contains("A", "C")
// → true

array.contains("Z")
// → false
```

***

### `remove (item)`
> If `self` contains `item`, removes it.

#### Signature
* `remove <U: Equatable> (element: U)`

#### Example
```
let array = ["A", "B", "C", "D"]
array.remove("B")
array
// → ["A", "C", "D"]
```