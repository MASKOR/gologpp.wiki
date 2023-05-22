# Definition
An exogneous action is something that can happen in the world, that is beyond the control of the agent (e.g. another robot touched our bumper, or we received a certain message via network).
An individual occurrence of an exogenous action (also called _ground_ exogenous action) is triggered by an exogenous _event_ in the platform backend.

As such, an exogenous action does not have a precondition.
It only has an `effect` and possibly a `mapping` and an optional `silent` setting:

## Syntax
```C#
exog_action EXOG_NAME(args...) {
effect:
  EFFECT_AXIOM,
  ...
mapping:
  ACTION_MAPPING
silent: BOOL
}
```