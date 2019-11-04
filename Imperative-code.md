An imperative statement is an expression that does not evaluate to a truth value or anything else.
Many control flow statements that are known from classical programming languages are also supported by `golog++`.
They are considered [deterministic imperative code](Deterministic-Imperative-Code).
In addition, `golog++` also supports [nondeterministic imperative constructs](Nondeterministic-Imperative-Code), which are mainly useful during planning.
Every imperative construct is either _possible_ or not, and once it has started executing, it can _fail_.

If an impossible statement is encountered during _online execution_, the program will block at that point.
Execution may continue in another parallel branch if there is one, or, if there is nothing else to do, `golog++` will block at that point and wait for exogenous events.

If an impossible statement is encountered during _offline planning_, the search will backtrack up to the last nondeterminism and choose a different alternative there until all possibilities have been exhausted.

