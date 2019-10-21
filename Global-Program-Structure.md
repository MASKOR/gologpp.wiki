A `golog++` program is composed two main parts.
The first part consists of zero or more forward declarations or definitions of:
* types
* fluents
* actions
* functions
* procedures

The second part is the main program. It receives no arguments from the outside, so it is not enclosed in a function signature. It can be a single simple or complex statement or a block of code enclosed in curly braces.

### Main Program Example 1:
Simple procedure call:

```C#
win();
```

### Main Program Example 2:
Complex statement

```C#
while (incoming_order())
    serve_coffee();
```

### Main Program Example 3:
Block of code

```C#
{
    prepare_stuff();
    explore();
    while (incoming_order())
        serve_coffee();
}
```