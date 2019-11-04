`golog++` is an agent programming framework that aims to make GOLOG-based languages accessible and safe to use.
A `golog++` program is comprised of a *Basic Action Theory* (BAT) and a (potentially nondeterministic) imperative program.
It is declarative because the only side effects are the effects of actions on the world as described by the BAT.
The BAT is the set of all [fluent](https://github.com/MASKOR/gologpp/wiki/Fluents) and [action](https://github.com/MASKOR/gologpp/wiki/Actions) definitions.
It represents the agent's general knowledge about how its world works.

In addition, `golog++` is strictly typesafe, so any definitions of domains, [compound types or list types](https://github.com/MASKOR/gologpp/wiki/Types) apply to both the BAT and the imperative code.

The main program can be a single simple or complex statement or a block of code enclosed in curly braces.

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