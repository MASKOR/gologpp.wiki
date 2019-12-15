In `golog++`, functions are truly functional expressions.
That is, they must return some value of a non-void type, and they are side-effect free.
In particular, that means they are always made up of exactly one expression of the appropriate type, and nowhere can they contain any instructions like action calls or other things that may appear in a curly-braced code block.

= Syntax
```C#
TYPE function NAME(TYPE arg1 [, ...]) = EXPRESSION_OF_TYPE
```
