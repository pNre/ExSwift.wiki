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
> If `n` is positive and `self` contains at least `n` elements, returns the `n-th` element.<br>
> If `n` is positive and `self` contains `n > count > 0` elements, returns the `n % count` element.<br>
> If `n` is negative, returns the `abs(n)-th` element counting from the end where `-1` is the last element.

#### Examples
##### `n > 0`
##### `n > count > 0`
##### `n < 0`