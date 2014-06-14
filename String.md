# Contents
* Properties
  - [`length`](#length)
* Instance methods
  - [Sub-strings](#sub-strings)
    - [`at`](#at)
  - [Pattern matching](#pattern-matching)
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
##Sub-strings
### `at`

* `at (indexes: Int...) -> String[]`

> Returns an array of characters at `indexes` in `self`.

#### Example

```
let str = "This is a string"
str.at(2, 3, 5)
// → ["i", "s", "i"]
```

##Pattern matching
### `matches`

* `matches (pattern: String, ignoreCase: Bool = false) -> NSTextCheckingResult[]?`

> Creates an `NSRegularExpression` object with `pattern` and returns all the matches in `self`.

#### Example

```
let string = "AB[31]"
let matches = string.matches("\\d+")!
let range = matches[0].rangeAtIndex(0)

string[range.location..(range.location + range.length)]
// → 31
```

#Class methods
#Operators