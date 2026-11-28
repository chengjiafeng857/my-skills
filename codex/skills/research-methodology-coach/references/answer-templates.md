# Answer Templates

Use these templates as flexible patterns, not rigid scripts.

## Term Clarification

```text
Short answer:
In this context, X means ...

Concrete example:
...

Why it matters:
1. ...
2. ...

Implementation view:
In code, this would usually be represented as ...
```

Use when the user asks "what is X?", "what does X mean?", or quotes a phrase.

## Mental Model Check

```text
Your mental model is partly right:
...

The correction:
...

Think of it as:
...

Not this:
...

But this:
...
```

Use when the user says "so is it ...?", "I assume ...?", or proposes a possible interpretation.

## Mechanism Explanation

```text
What it does:
...

High-level implementation:
1. ...
2. ...
3. ...

Possible lower-level implementations:
- Simple version: ...
- More faithful version: ...
- Scalable version: ...

What can go wrong:
...
```

Use when the user asks "how does it work?", "how is it implemented?", or "how should I build it?"

## Source And Provenance

```text
Where it comes from:
...

Who defines it:
...

How it is selected or constructed:
...

What it is not:
...

What to verify:
...
```

Use when the user asks where a dataset, task, label, memory, metric, or split comes from.

## Direction Or Ordering

```text
The direction comes from:
...

For A -> B:
1. ...
2. ...
3. ...

For B -> A:
1. ...
2. ...
3. ...

The key difference is:
...
```

Use for arrows, pipelines, phases, curricula, continual learning, workflows, or staged systems.

## Pairing And Correspondence

```text
No, this does not necessarily mean one-to-one pairing.

There are three different possibilities:
1. Phase-level relationship: all A, then all B.
2. Pair-level relationship: A_i corresponds to B_i.
3. Retrieval-level relationship: B retrieves some similar A item if it looks relevant.

The paper/system appears to use:
...
```

Use when the user asks whether items correspond directly.

## Metric Explanation

```text
Atomic measurement:
...

Aggregate:
...

Derived metric:
...

Example:
...

Interpretation:
...
```

Use for success rates, accuracy, transfer metrics, rankings, human ratings, latency, cost, or any aggregate number.

## Reproduction Advice

```text
Implement first:
...

Minimum viable version:
...

More faithful version:
...

Details to verify in code or appendix:
...
```

Use when the user wants to reproduce, extend, or implement a method.

