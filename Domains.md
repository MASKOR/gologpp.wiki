A domain is a definition of a named set of values of a certain type.
It can be a verbatim set of values, or a composition of other domains.
It is only allowed at the global scope.

# Global domain definition
```C#
TYPE domain NAME = DOMAIN_EXPRESSION;
```

# Domain expressions
## Verbatim set expression
```C#
{ ELEM1 [ , ELEM2 ... ] }
```
All elements must be of the type of the domain, and they must be verbatim values (i.e. no function calls etc.).

## Domain composition
```C#
DOMAIN_LHS | DOMAIN_RHS // Union
DOMAIN_LHS & DOMAIN_RHS // Intersection
DOMAIN_LHS \ DOMAIN_RHS // Difference
```
`DOMAIN_LHS` and `DOMAIN_RHS` can be arbitrary [domain expressions](Domains#domain-expressions), but they must be of the same type.

## Bugs
See [issue #13](/MASKOR/gologpp/issues/13)