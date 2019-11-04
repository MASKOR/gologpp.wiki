## Block of code
Syntax:
```
{
    IMPERATIVE_STATEMENT
    [IMPERATIVE_STATEMENT ...]
}
```
Execute each `IMPERATIVE_STATEMENT` in succession.

**Fails**: When one of its elements fails.

**Possible**: Iff the first element is possible.

## While loop
Syntax:
```
while (BOOLEAN_EXPRESSION)
    IMPERATIVE_STATEMENT
```
**Fails**: When `IMPERATIVE_STATEMENT` fails.

**Possible**: Iff `BOOLEAN_EXPRESSION` is false or `IMPERATIVE_STATEMENT` is possible.

## Conditional branching
Syntax:
```
if (BOOLEAN_EXPRESSION)
    IMPERATIVE_STATEMENT
[ else
    IMPERATIVE_STATEMENT ]
```
**Fails**: When the executed `IMPERATIVE_STATEMENT`.

**Possible**: Iff according to the `BOOLEAN_EXPRESSION` the respective `IMPERATIVE_STATEMENT` is possible.

## Testing for a boolean condition
Block until some condition holds.
Syntax:
```
test(BOOLEAN_EXPRESSION);
```
**Fails**: Never.

**Possible**: Iff `BOOLEAN_EXPRESSION` evaluates to `true` in the current situation.

## Concurrent execution
Syntax:
```
concurrent {
    IMPERATIVE_STATEMENT
    [ IMPERATIVE_STATEMENT ... ]
}
```
Execute multiple imperative branches in parallel.

**Caution**: Concurrent execution is currently undefined during planning. Thus it should not be placed anywhere under a [solve](Deterministic-Imperative-Code#planning-with-reward-function) statement.

**Fails**: When all of the `IMPERATIVE_STATEMENT`s have failed.

**Possible**: Iff at least one `IMPERATIVE_STATEMENT` is possible.

## Planning with reward function
Syntax:
```
solve (HORIZON, REWARD_FUNC)
    IMPERATIVE_CODE
```
Find the executable (possible) choice for all nondeterminisms within `IMPERATIVE_CODE` that results in the highest cumulative reward from `REWARD_FUNC`.
The search depth is limited to `HORIZON` primitive actions.
**Caution:** Note that both the _start_ and the _end_ of a [durative action](Actions) count as one primitive action.

## Return from function
Syntax:
```
RET_TYPE function NAME(TYPE1 arg1 [ , TYPE2 arg2 ... ])
    return RET_TYPE_EXPRESSION;
```
A `return` must be the one and only statement in a function.

## Action call
See [Action execution](Actions#execution).