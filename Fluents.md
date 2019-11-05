A fluent is an n-ary relational or functional symbol that can be changed by executing actions.

# Definition
A fluent is defined by its signature, an initial configuration and an optional domain restriction.

## Fluent Definition Example
```C#
symbol fluent location(symbol x) {
domain:
    x in KnownObjects
initially:
    (yellow_cup) = table;
    (green_cup) = table;
}
```

The `initially:` block can also take a general form:
```C#
bool fluent visited(symbol location) {
initially:
    (location) = false;
}
```