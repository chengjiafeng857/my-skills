# Question Raising

Use this reference when the user wants the skill to generate the kind of questions they should ask next.

The goal is not to produce generic comprehension questions. The goal is to raise questions that progressively reveal the hidden structure of a paper, method, system, dataset, algorithm, or implementation.

## Core Principle

Generate questions as a **debugging path for understanding**.

Each question should inspect exactly one layer:

```text
meaning -> concrete example -> unit -> source -> boundary -> order -> pairing -> state -> comparison -> implementation
```

The questions should feel like a careful researcher discovering the next ambiguity after each answer.

## Good Question Properties

A good question is:

- **situated**: it names the current object, condition, metric, dataset, method, or variable.
- **diagnostic**: answering it would remove a real ambiguity.
- **progressive**: it follows naturally from the previous question.
- **specific**: it asks about one distinction at a time.
- **operational**: it can be answered by pointing to data, code, state, order, logs, formulas, or text.
- **implementation-aware**: it nudges toward what must be represented, stored, computed, reset, or compared.

Avoid questions that are broad but low-yield:

```text
What is the paper about?
What are the limitations?
How does the method work?
Why is this important?
```

Prefer questions that expose structure:

```text
Is "Task A" a single task instance, a task family label, or an author-defined experimental condition?
When computing this metric, what memory does the agent already contain?
Are the B examples paired with A examples, or only drawn from a related family?
Does the baseline define an evaluation subset, or does it affect what the memory agent trains on?
```

## Question Ladder Template

When generating questions, use this shape:

```text
Start broad:
1. [Meaning question]
   Why this matters: ...

Ground it:
2. [Concrete example question]
   Why this matters: ...

Find the raw unit:
3. [Atomic-unit question]
   Why this matters: ...

Check source and boundaries:
4. [Provenance question]
   Why this matters: ...

5. [Train/test/state boundary question]
   Why this matters: ...

Drill into protocol:
6. [Order or pairing question]
   Why this matters: ...

7. [State-at-time question]
   Why this matters: ...

Move toward reproduction:
8. [Implementation question]
   Why this matters: ...
```

Do not always output all eight. Choose the next 3-7 questions based on where the conversation currently is.

## If The User Is At The Beginning

If the user only has a broad topic, generate questions in this order:

```text
1. What exactly is the main object here: a task, dataset, method, memory, metric, or condition?
2. Can we walk through one concrete instance from input to output?
3. What is the smallest raw record or event that later results are built from?
4. Where does that record come from?
5. What is the baseline or comparison condition?
```

## If The User Already Has A Partial Model

If the user has already understood the broad setup, generate narrower questions:

```text
1. At this exact step, what state has already been accumulated?
2. Is this label from the benchmark, the paper authors, or the code?
3. Are these items paired one-to-one, grouped by family, or only related through retrieval?
4. Does evaluation read from memory only, or can it also write new memory?
5. What has to be logged per instance before the aggregate metric can be computed?
```

## If The User Is Preparing To Reproduce

Generate questions that force implementation decisions:

```text
1. What files or dataset fields define the raw instances?
2. What exact split construction prevents leakage?
3. What state is reset between runs, seeds, or tasks?
4. What is stored after each episode or example?
5. What retrieval/query is performed before each decision?
6. What per-instance outputs must be logged before computing metrics?
7. Which details are missing from the paper and must be verified in code or appendix?
```

## Output Format

Prefer:

```text
The next good questions are:

1. ...
   This checks whether ...

2. ...
   This checks whether ...
```

If helpful, add a short note:

```text
These questions are ordered this way because each one depends on the previous answer.
```

## Calibration Examples

Weak:

```text
What are the tasks?
How does memory work?
What are the results?
```

Better:

```text
1. Is "task" here a single episode, a benchmark family, or an author-defined experimental condition?
   This prevents mixing up task instances with task families.

2. When the agent starts the second phase, what memory records already exist?
   This makes the direction/order operational.

3. Are second-phase examples explicitly paired with first-phase examples, or does similarity only happen through retrieval?
   This separates dataset construction from retrieval behavior.
```

