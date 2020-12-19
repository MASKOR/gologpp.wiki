# Taptenc Semantics
With the [taptenc](https://github.com/TarikViehmann/taptenc) semantics, we can process constraints of the following forms:

```ebnf
Constraint ::= ActionFormula ":" StateFormula

ActionFormula ::= Hook "(" ActionSpec ")" 
                  | ActionFormula "|" ActionFormula
Hook ::= "start" | "end" | "finish" | "fail" | "cancel"
ActionSpec ::= ActionName "(" [ ActionArgs ] ")"
ActionArgs ::= "*" | Value [ "," ActionArgs ]

StateFormula ::= AtomicSF 
                 | UnaryOp AtomicSF
                 | AtomicSF BinaryOp AtomicSF
AtomicSF ::= "state" "(" Component ")"
             | AtomicSF "|" AtomicSF
             | "!" AtomicSF
UnaryOp ::= "future" | "past"

BinaryOp ::= "until" | "since"
```

Note that the general _golog++_ constraint syntax is less restrictive than this, so when more powerful platform semantics are implemented the parser hopefully won't have to be extended.