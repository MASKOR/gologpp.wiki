In `golog++`, functions are pure functional expressions.
That is, they must return some value of a non-void [type](Types), and they are side-effect free.
In particular, that means they are always made up of exactly one expression of the appropriate type, and nowhere can they contain any instructions like action calls or other things that may appear in a curly-braced code block.

## Syntax
```C#
TYPE function NAME(TYPE arg1 [, TYPE arg2 ...]) = EXPRESSION_OF_TYPE
```


## Examples
A function that returns the sum of two numbers:
```C#
number function plus(number lhs, number rhs) = lhs + rhs
```
A function that returns true if a number is greater than ten:
```C#
bool function gt10(number n) =
    if (n > 10)
        true
    else
        false
```
Alternative definition:
```C#
bool function gt10(number n) = n > 10
```

