`golog++` is an agent programming framework that aims to make GOLOG-based languages accessible and safe to use.
A `golog++` program is comprised of a *Basic Action Theory* (BAT) and a (potentially [nondeterministic](Nondeterministic-Imperative-Code)) imperative [program](Deterministic-Imperative-Code).
It is declarative because the only side effects are the effects of actions on the world as described by the BAT.
The BAT is the set of all [fluent](Fluents) and [action](Actions) definitions.
It represents the agent's general knowledge about how its world works.

In addition, `golog++` is strictly typesafe, so any definitions of [domains](Domains), [compound types or list types](Types) apply to both the BAT and the imperative code.

The main program is conventionally a procedure called `main()`.

```C#
procedure main() {
    while (incoming_order())
        serve_coffee();
}
```

`serve_coffee()` could be another [procedure](Imperative-code) or an [action](Actions) call.