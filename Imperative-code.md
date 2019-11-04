An imperative statement is an expression that does not evaluate to a truth value or anything else. It is either executable or not, and once it has started executing, it can fail.

### block
Syntax:
```C#
{
    <IMPERATIVE_STATEMENT>
    [<IMPERATIVE_STATEMENT> ...]
}
```
Fails: When one of its elements fails.

Possible: Iff the first element is possible.

### while
Syntax:
```C#
while(<BOOLEAN EXPRESSION>)
    <IMPERATIVE_STATEMENT>
```
Fails: When `<IMPERATIVE_STATEMENT>` fails.

Possible: Iff `<BOOLEAN_EXPRESSION>` is false or `<IMPERATIVE_STATEMENT>` is possible.


