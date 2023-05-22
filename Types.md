# Basic Types
`golog++` is a strictly typed language without implicit conversion.
The basic types `bool`, `number` and `string` are always defined.
All other types are user-defined.

`golog++` does not distinguish between floating-point and integral numbers, and it does not specify any conversion logic.
Number conversion is handled by the semantics backend, which should be transparent to the programmer.

All non-strings can be converted to strings with the `to_string(_)` function, and strings can be concatenated with the `+` operator.

# Symbols
A symbol is a known, unquoted name that must be defined as an element of some [domain](Domains) before it can be referenced anywhere else in the code.

# User-defined Types
User-defined types are structures: Either [Domains](Domains), _lists_ of an arbitrary number of elements of the same type (accessible by index), or compounds of a finite number of named elements which can have different types.
Since there is an infinite number possible type compositions, new complex types must be defined before they can be used anywhere in the code.

## Lists
### Type definition syntax
```C#
list[TYPE]
```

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

Compound access:
```C#
procedure print_vector(Vector3 v) {
    print("( x=" + v.x + ", y=" + v.y + ", z=" + v.z + ")");
}
```