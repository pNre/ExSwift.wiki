## Contents
* [Instance methods](instance-methods)


***


## Instance methods
### `first`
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


### `last`
> If `self` contains at least one element (`count > 0`), returns its last element (`self[count - 1]`).

#### Signatures
* `last () -> Element?`

#### Example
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