A fluent is an n-ary relational or functional symbol that can be changed by executing actions.

# Definition
A fluent is defined by its signature, an initial configuration and an optional domain restriction.
```C#
TYPE fluent NAME( TYPE arg1 [ , TYPE arg2 ]... ) {
initially:
    (arg1_value1 [, arg2_value1 ...]) = fluent_value1
    [ , arg1_value2 [, arg2_value2 ...]) = fluent_value2 ] ...
domain:
    arg1 in DOMAIN_NAME_A
    [ , arg2 in DOMAIN_NAME_B ]
}
```