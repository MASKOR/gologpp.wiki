A fluent is an n-ary relational or functional symbol that can be changed by executing actions.

# Definition
A fluent is defined by its signature, an initial configuration and an optional domain restriction.

## Fluent Definition Example
```C#
location fluent location(object x) {
initially:
    (yellow_cup) = table;
    (green_cup) = table;
}
```
Here, `location` and `object` would typically be [domains](Domains).
The definition thus says that the objects `yellow_cup` and `green_cup` are initially at the location `table`.
The `initially:` block can also take a general form:
```C#
bool fluent visited(symbol location) {
initially:
    (location) = false;
}
```
In this case, the fluent `visited(location)` is initially `false` for any location.