# Basic Types
`golog++` is a strictly typed language without implicit conversion.
The basic types `bool`, `number`, `string` and `symbol` are always defined.

`golog++` does not distinguish between floating-point and integral numbers, and it does not specify any conversion logic.
Number conversion is handled by the semantics backend, which should be transparent to the programmer.

All non-strings can be converted to strings with the `to_string(_)` function, and strings can be concatenated with the `+` operator.

## Symbol
A **symbol** is a known, unquoted name that must be defined as an element of some [domain](Domains) before it can be referenced anywhere else in the code.

# Complex types
## Lists
Lists are also strictly typesafe, and thus each list type must be explicitly defined before it can be used.
### List Type Definition Example:
```C#
list[number]
list[list[number]]
```
This defines two list types. One that contains numbers and one that contains lists of numbers.

## Compounds
A compound is a typesafe key-value structure that can contain elements of mixed types.
### Compound Type Definition Example:
```C#
compound Quaternion {
    number x,
    number y,
    number z,
    number w
}

compound Vector3 {
    number x,
    number y,
    number z   
}

compound Pose {
   Vector3 trans,
   Quaternion rot,
   string frame 
}
```