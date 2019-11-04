### Nondeterministic choice
Choose one of the given `IMPERATIVE_STATEMENT`s for execution.
Syntax:
```
choose {
    IMPERATIVE_STATEMENT
    [ IMPERATIVE_STATEMENT ... ]
}
```

Fails: When the chosen `IMPERATIVE_STATEMENT` fails.

Possible: Iff at least one of the given `IMPERATIVE_STATEMENT`s is possible.