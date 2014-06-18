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

* `partial <P, T> (function: (P...) -> T, _ parameters: P...) -> ((P...) -> T)`

> Creates a function that, when called, invokes `function` with any additional partial arguments prepended to those provided to the new function.

#### Example
```swift
let add = {
    (params: Int...) -> Int in
    return params.reduce(0, { return $0 + $1 })
}

let add5 = Ex.partial(add, 5)

add5(10)
// → 15

add5(1, 2)
// → 8
```

***

###`bind`

* `bind <P, T> (function: (P...) -> T, _ parameters: P...) -> (Void -> T)`

> Creates a function that, when called, invokes `function` with `parameters`.

#### Example
```swift
let concat = {
    (params: String...) -> String in
    return params.implode(" ")!
}

let helloWorld = Ex.bind(concat, "Hello", "World")

helloWorld()
// → Hello World
```
