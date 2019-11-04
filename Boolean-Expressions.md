A boolean expression is everything that evaluates to a truth value and can thus be used as a condition.

## Operations on lists of boolean values
```C#
pop_front(LIST_EXPR)
pop_back(LIST_EXPR)
LIST_EXPR[INDEX]
```

## Boolean field access
```C#
COMPOUND_EXPR . BOOLEAN_FIELD_NAME
```

## Verbatim truth value
```C#
true
false
```

## Boolean operations
```C#
BOOLEAN_EXPR & BOOLEAN_EXPR  // Conjunction
BOOLEAN_EXPR | BOOLEAN_EXPR  // Disjunction
BOOLEAN_EXPR == BOOLEAN_EXPR // Equivalence
BOOLEAN_EXPR != BOOLEAN_EXPR // XOR
BOOLEAN_EXPR -> BOOLEAN_EXPR // Implication
```

## Comparison
```C#
EXPR == EXPR
EXPR != EXPR
EXPR > EXPR
EXPR >= EXPR
EXPR < EXPR
EXPR <= EXPR
```

## Negation
```C#
! BOOLEAN_EXPR
```

## Quantification
```C#
exists (VAR) BOOLEAN_EXPR(VAR)
forall (VAR) BOOLEAN_EXPR(VAR)
```
