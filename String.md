# Contents
* Properties
  - [`length`](#length)
* Instance methods
  - [`at`](#at)
  - [`matches`](#matches)

  - [`capitalized`](#capitalized)
  - [`ltrimmed`](#ltrimmed)
  - [`rtrimmed`](#rtrimmed)
  - [`trimmed`](#trimmed)

  - [`insert`](#insert)

  - [`explode`](#explode)

* Class methods
  - [`random`](#random)

* Operators
  - [`Subscript`](#subscript)
  - [`Star`](#star)
  - [`Matching`](#matching)

#Properties
### `length`

> Length of `self`.

#### Example

```
"Hello".length
// → 5
```

#Instance methods
### `at`

* `at (indexes: Int...) -> String[]`

> Returns an array of characters at `indexes` in `self`.

#### Example

```
let str = "This is a string"
str.at(2, 3, 5)
// → ["i", "s", "i"]
```

#Class methods
#Operators