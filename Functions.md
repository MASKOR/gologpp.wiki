In `golog++`, functions are truly functional expressions.
That is, they must return some value of a non-void type, and they are side-effect free.
In particular, that means they are always made up of exactly one expression of the appropriate type, and nowhere can they contain any instructions like action calls or other things that may appear in a curly-braced code block.

## Syntax
```C#
TYPE function NAME(TYPE arg1 [, TYPE arg2 ...]) = EXPRESSION_OF_TYPE
```

## Example
A function that returns the sum of two numbers:
```C#
number function plus(number lhs, number rhs) = lhs + rhs
```

For the syntax of the respective available expression types, see:
- [Boolean Expressions](Boolean-Expressions)
- [Numeric Expressions (TODO)](Numeric-Expressions)
- [String Expressions (TODO)](String-Expressions)
- [Symbols (TODO)](Symbols)
- [Lists (TODO)](Lists)
- [Compounds (TODO)](Compounds)