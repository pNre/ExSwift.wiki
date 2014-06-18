# ExSwift
The following methods are defined as `static` on the `class ExSwift` or `class Ex : ExSwift`.
- Methods
 - [`after`](#after)
 - [`once`](#once)
 - [`partial`](#partial)
 - [`bind`](#bind)

#Methods

###`after`

* `after <P, T> (n: Int, call: (P...) -> T) -> ((P...) -> T?)`
* `after <T> (n: Int, call: Void -> T) -> (Void -> T?)`

> Returns a function `f: (P...) -> T?` that executes `call` only after being called `n` times.

#### Example
```swift
let f = Ex.after(2, { println("Ciao") })
f()
// → 
f()
// → 
f()
// → Ciao
f()
// → Ciao
```

***

###`once`

* `once <P, T> (call: (P...) -> T) -> ((P...) -> T?)`
* `once <T> (call: Void -> T) -> (Void -> T?)`

> Returns a function `f: (P...) -> T?` that executes `call` once.

#### Example
```swift
let greet = Ex.once { (names: String...) -> () in println("Hello " + names[0]) }

greet("World")
// → Hello World

greet("People")
// → 
```

***

###`partial`

***

###`bind`