With the [taptenc](https://github.com/TarikViehmann/taptenc) semantics, we can process constraints of the following forms:

```ebnf
Constraint ::= ActionFormula ":" StateFormula
ActionFormula ::= Hook "(" ActionSpec ")" | ActionFormula "|" ActionFormula
```