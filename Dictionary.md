# Contents
* Instance methods
  - [Iteration](#iteration)
    - [`each`](#each)
  - [Items accessing](#items-accessing)
    - [`has`](#has)
    - [`pick`, `at`](#pick)
  - [Items testing](#items-testing)
    - [`any`](#any)
    - [`all`](#all)
  - [Sets](#sets)
    - [`difference`](#difference)
    - [`union`](#union)
    - [`intersection`](#intersection)
  - [Transformation](#transformation)
    - [`filter`](#filter)
    - [`map`](#map)
    - [`mapValues`](#mapvalues)
    - [`reduce`](#reduce) 
    - [`groupBy`](#groupby) 
    - [`countBy`](#countby)
  - [Mutating methods](#mutating-methods)
    - [`shift`](#shift) 
  - [More](#more)
    - [`isEmpty`](#isempty)
    - [`merge`](#merge)

* Operators
  - [*Minus*: difference](#minus)
  - [*And*: intersection](#and)
  - [*Or*: union](#or)

# Instance Methods
## Iteration
### `each`

* `each (eachFunction each: (KeyType, ValueType) -> ())`

> Calls `eachFunction` for each `(key, value)` couple in `self`.

#### Examples

##### Without indexes
```swift
let dictionary = ["A": 1, "B": 2, "C": 3]
dictionary.each { key, value in println(key, value) }
/* Prints → */
// (A, 1)
// (B, 2)
// (C, 3)
```

## Items accessing
### `has`

* `has (key: KeyType) -> Bool`

> Returns `true` if `key` is in `self`, `false` otherwise. 

#### Examples

##### Without indexes
```swift
let dictionary = ["A": 1, "B": 2, "C": 3]
dictionary.has("A")
// → true
```
