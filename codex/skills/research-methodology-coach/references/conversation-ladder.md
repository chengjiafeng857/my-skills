# Conversation Ladder

Use this reference when the user is asking a chain of follow-up questions and the conversation needs to preserve the pattern of progressive clarification.

## Goal

Guide the user from a fuzzy phrase to an operational mental model. The desired end state is that the user can explain:

- what the object is,
- where it comes from,
- when it is used,
- what state it changes,
- what it is compared against,
- what would need to be implemented to reproduce it.

## The Ladder

### 0. Preserve the prior step

Before answering a follow-up, identify which earlier explanation the user is now drilling into.

Use this internal framing:

```text
Previous answer established: ...
User is now asking about: ...
Therefore answer at this narrower layer: ...
```

Do not restart from the broad topic unless the user asks for a reset.

### 1. Anchor the selected phrase

When the user quotes or selects a phrase, begin by defining that phrase in the narrow context where it appears.

Do:

```text
In this setup, X means ...
```

Avoid:

```text
X is a broad concept in machine learning...
```

### 2. Give a toy instance

Make one tiny example with concrete names. Use fake but realistic values if the source does not provide one.

Good examples:

```text
Task: put a clean mug in the cabinet
Memory: a previous successful trajectory for putting a mug in a cabinet
Retrieved item: "find mug -> take mug -> go cabinet -> put mug"
```

```text
User request: "book a meeting"
Stored experience: "check calendar -> find free slot -> send invite"
```

### 3. Identify the hidden distinction

Most confusion comes from two things sharing one word. State the distinction directly.

Common distinctions:

- train set vs test set
- task family vs task instance
- label vs mechanism
- stored memory vs retrieved memory
- baseline condition vs experimental condition
- source data vs evaluation subset
- phase order vs item pairing
- paper concept vs code implementation
- one episode vs aggregate metric
- high-level method vs low-level data structure

### 4. Convert arrows into timelines

When the user asks about directions such as `A -> B`, turn the arrow into a sequence.

```text
A -> B means:
1. Start with initial state.
2. Process A.
3. Store or update state.
4. Process B using the updated state.
5. Evaluate the requested target.
```

Then state what the arrow does not mean:

```text
It does not mean A_i is paired with B_i unless the paper explicitly says so.
```

### 5. Make state visible

If the method has memory, parameters, cache, context, retrieved examples, labels, or accumulated data, show state before and after each phase.

```text
Before A: memory = empty
After A: memory = A experiences
After B: memory = A experiences + B experiences
During evaluation: retrieval reads from this memory, but test outcomes are not written unless the protocol says so
```

### 6. Reduce metrics to atomic records

For metrics, ask: "What is the smallest raw observation?"

Examples:

```text
success_i in {0, 1}
latency_i in milliseconds
rating_i from 1 to 5
correct_i in {0, 1}
edge exists or not
retrieved item rank
```

Then explain aggregation:

```text
Metric = average or difference over a defined subset of atomic records.
```

### 7. Separate source from subset

When a baseline defines a subset, be explicit that the baseline may be used for analysis, not training.

```text
The no-memory run defines which test cases are "already solvable."
The memory agent is not trained on those test cases.
Those cases are only used as an evaluation subset.
```

### 8. End with implementation consequences

For reproducibility or extension, end with concrete objects to build.

```text
To reproduce this, you need:
1. A loader that separates train/test.
2. A loop that processes phases in order.
3. A memory write function after each training episode.
4. A retrieval function before each decision.
5. A scorer that logs per-instance outcomes before computing aggregate metrics.
```

## When the User Is Still Confused

Do not simply rephrase the same abstraction. Move down one level:

- If the user asks about a metric, show a table of raw rows.
- If the user asks about direction, show an ordered list.
- If the user asks about a task, show one concrete instance.
- If the user asks about memory, show what is stored and what is retrieved.
- If the user asks about a label, say who created the label and where it appears.
