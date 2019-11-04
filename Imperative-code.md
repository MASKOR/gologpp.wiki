An imperative statement is an expression that does not evaluate to a truth value or anything else.
It is either _possible_ or not, and once it has started executing, it can _fail_.

If an impossible statement is encountered during _online execution_, the program will block at that point.
Execution may continue in another parallel branch if there is one, or, if there is nothing else to do, `golog++` will block at that point and wait for exogenous events.

If an impossible statement is encountered during _offline planning_, the search will backtrack up to the last nondeterminism and choose a different alternative there until all possibilities have been exhausted.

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

