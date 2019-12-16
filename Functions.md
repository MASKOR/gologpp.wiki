In `golog++`, functions are truly functional expressions.
That is, they must return some value of a non-void type, and they are side-effect free.
In particular, that means they are always made up of exactly one expression of the appropriate type, and nowhere can they contain any instructions like action calls or other things that may appear in a curly-braced code block.

## Syntax
```C#
TYPE function NAME(TYPE arg1 [, TYPE arg2 ...]) = EXPRESSION_OF_TYPE
```
For the syntax of the respective available expression types, see:
- [Boolean Expressions](Boolean-Expressions)
- [Numeric Expressions (TODO)](Numeric-Expressions)
- [String Expressions (TODO)](String-Expressions)
- [Symbols (TODO)](Symbols)
- [Lists (TODO)](Lists)
- [Compounds (TODO)](Compounds)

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

