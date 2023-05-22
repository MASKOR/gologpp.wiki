An exogenous function can be called by the agent like a regular function, but its result is not defined by the golog++ program.
Instead, the call is passed on to the platform backend, which is then responsible for producing a result.
This implies that the agent has no knowledge about the relation between the current world (fluent) state and the return value of any given `exog_function`.

A typical use case is reading sensor inputs that are always available (encoders, battery charge, etc.).
Exogenous functions are also used to query the sensed value after completing a sensing action.

# Syntax
```C#
TYPE exog_function NAME(ARGS...) // No body, implementation lives in the platform backend
```

