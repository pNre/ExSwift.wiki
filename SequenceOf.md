# Contents
* [SequenceOf](#sequenceof)
* [Instance methods](#instance-methods)
    - [`first`](#first)
    - [`any`](#any)
    - [`get`](#get)
    - [`indexOf`](#indexOf)
    - [`filter`](#filter)
    - [`reject`](#reject)
    - [`skipWhile`](#skipWhile)
    - [`skip`](#skip)
    - [`contains`](#contains)
    - [`take`](#take)
    - [`takeWhile`](#takeWhile)

# SequenceOf

The following operations can be performed on sequences and are evaluated lazily. Each operation only takes the data it requires from the source sequence in order to return its result. 

The `Sequence` protocol cannot be extended, hence the following are extensions to `SequenceOf`. They can be used as follows:

```
var source: Sequence = ...
var filteredSequence = SequenceOf(source).filter { ... }
```

# Instance Methods