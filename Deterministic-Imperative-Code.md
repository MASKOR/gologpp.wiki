### Block of code
Syntax:
```
{
    IMPERATIVE_STATEMENT
    [IMPERATIVE_STATEMENT ...]
}
```
Fails: When one of its elements fails.

Possible: Iff the first element is possible.

### While loop
Syntax:
```
while (BOOLEAN_EXPRESSION)
    IMPERATIVE_STATEMENT
```
Fails: When `IMPERATIVE_STATEMENT` fails.

Possible: Iff `BOOLEAN_EXPRESSION` is false or `IMPERATIVE_STATEMENT` is possible.

### Conditional branching
Syntax:
```
if (BOOLEAN_EXPRESSION)
    IMPERATIVE_STATEMENT
[ else
    IMPERATIVE_STATEMENT ]
```
Fails: When the executed `IMPERATIVE_STATEMENT`.

Possible: Iff according to the `BOOLEAN_EXPRESSION` the respective `IMPERATIVE_STATEMENT` is possible.

### Testing for a boolean condition
Syntax:
```
test(BOOLEAN_EXPRESSION);
```
Fails: Never.

Possible: Iff `BOOLEAN_EXPRESSION` evaluates to `true` in the current situation.

