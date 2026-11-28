# User Question Patterns

Use this reference when the user asks a sequence of follow-up questions and the important signal is the kind of thing they are trying to understand, not the literal wording.

The user's questions often form a ladder. Each question probes one hidden layer of the system. Answer the probed layer directly.

## Pattern Map

| User question shape | Underlying thing the user is probing | Best answer move |
| --- | --- | --- |
| "What is X?" | Local meaning of a term | Define X in this specific context, then give one tiny example. |
| "Give me an example in this setup/paper/system." | How the term behaves in a concrete instance | Walk through one minimal instance step by step. |
| "Is everything based on success rate / labels / logs / records?" | Atomic measurement or raw evidence | Identify the smallest raw unit, then show aggregation. |
| "Give me one sentence for A/B/C." | Compression checkpoint | Provide short definitions after the detailed model is established. |
| "Where does X come from?" | Provenance | State whether X comes from a benchmark, dataset, authors, code, user config, runtime state, or evaluator. |
| "Is it trained on these same tasks?" | Boundary and leakage | Separate train/test/validation/analysis-only pools and say what is read or written. |
| "Where does the direction/order come from?" | Timeline | Convert arrows, curricula, phases, or pipelines into ordered steps. |
| "Does every B correspond to A?" | Pairing and matching | Distinguish one-to-one pairing, phase-level grouping, sampled relatedness, and retrieval-time similarity. |
| "Are we using A+B memory/data/context here?" | State at evaluation | Show the state contents at the exact point the metric or decision is computed. |
| "What are the criteria for choosing A and B?" | Design principle | Explain what properties make the pair useful and what would be bad choices. |
| "Is task family / label / category from the benchmark?" | Label ownership | Identify who defines the vocabulary and whether the paper reuses or creates it. |
| "How would I implement this?" | Reproduction path | Separate minimal implementation, faithful implementation, and details to verify. |

## Progression To Preserve

The user often moves from surface language to operational structure:

```text
term -> example -> raw unit -> metric/comparison -> source -> boundary -> order -> pairing -> state -> design criteria -> implementation
```

Do not flatten this into a generic explanation. Each follow-up is narrowing a different ambiguity.

## How Questions Come Up Over Time

The user usually does not know the next important question until the previous answer exposes a new hidden distinction. Preserve that discovery process.

Typical progression:

```text
1. Broad orientation:
   "What is X?"

2. Concrete grounding:
   "Give me an example of X in this setup."

3. Measurement or mechanism:
   "Is the data/metric/result all based on Y?"

4. Atomic clarification:
   "So the atomic thing is one task/row/outcome?"

5. Compression checkpoint:
   "Give me a one-sentence explanation."

6. Provenance:
   "Where does this task/label/data come from?"

7. Boundary check:
   "Is the model trained on the same things used for evaluation?"

8. Direction/order:
   "Where does A -> B come from?"

9. Pairing check:
   "Does every B correspond to one A, or is it all A then all B?"

10. State-at-time:
   "At this metric, does the agent have A+B memory?"

11. Design criteria:
   "What makes A and B a good pair?"
```

The important pattern is not the exact order. The important pattern is **progressive narrowing**:

```text
general object -> concrete instance -> hidden unit -> boundary -> temporal state -> design implication
```

## How To Preserve The Zoom-In Rhythm

When answering a later follow-up:

- Begin at the current narrow focus, not at the original broad topic.
- Use previous answers as assumed context.
- Mention only the earlier context needed to disambiguate the current question.
- Treat "so..." questions as requests to validate the user's current mental model.
- Treat "where does..." questions as provenance questions, even if the previous answer was mechanistic.
- Treat "is every..." questions as unit-level correspondence questions, not general relatedness questions.
- Treat "are we using..." questions as state-at-time questions.
- Treat "what would be criteria..." questions as design/reproduction questions.

Example:

```text
User first asks: "What is memory here?"
Answer defines memory.

User later asks: "So when computing BWT, are we using A+B memory?"
Do not define memory again.
Answer the narrower state question:
"Yes. At the BWT evaluation point, memory contains A training memories plus B training memories..."
```

## How To Handle Branching Questions

Sometimes the user presents multiple possible mental models:

```text
Are we doing:
1. every B corresponds to A,
2. all A then all B,
3. [(A -> B) x N]?
```

Answer by mapping each option:

```text
Not option 1: ...
Yes, closest to option 2: ...
Not option 3: ...
```

Then give the corrected compact model:

```text
[A phase stream] -> [B phase stream]
```

This style is useful because the user is not merely asking for the right answer; they are testing competing possible structures.

## How To Respond To Each Layer

### Term Anchor

Answer:

```text
In this context, X means ...
```

Then show one concrete object:

```text
For example, one X could look like ...
```

Avoid broad background unless the user asks for it.

### Concrete Instance

Build a tiny trace:

```text
Input:
...

Step 1:
...

Step 2:
...

Result:
...
```

The example should be small enough that the hidden structure is visible.

### Atomic Basis

Identify the raw row before the metric:

```text
Atomic record:
item_id -> outcome
```

Then explain:

```text
Metric = aggregation over those records
```

If the user asks "is everything based on X?", answer yes/no and name exceptions.

### Source / Provenance

Use this shape:

```text
X comes from:
...

It is defined by:
...

It is used by the paper/system as:
...

It is not:
...
```

This is especially important when a word could be a benchmark label, an author-created grouping, a code variable, or an emergent retrieval result.

### Boundary / Leakage

Draw pools:

```text
Source data
|-- train
|-- test
|-- analysis subset
```

Then say what the agent/model/system sees:

```text
Training reads/writes: ...
Evaluation reads: ...
Evaluation writes: ...
Analysis uses: ...
```

When a baseline defines a subset, say explicitly whether that subset is used for training or only for analysis.

### Ordering / Direction

Turn direction into a stateful sequence:

```text
A -> B means:
1. Start with state S0.
2. Process A.
3. Update state to S_A.
4. Process B using S_A.
5. Evaluate the requested target.
```

Then state what the direction does not mean.

### Pairing / Correspondence

Offer the possible interpretations:

```text
It could mean:
1. one-to-one paired items,
2. all A then all B,
3. same family/category but unpaired instances,
4. retrieval later finds similar items.
```

Then identify which interpretation is supported.

### State At Evaluation

Show exact state:

```text
At this metric:
memory/data/context contains ...
It does not contain ...
The comparison is against ...
```

This answers questions like "are we using A+B memory?" or "does the model already know B?"

### Design Criteria

When the user asks what makes a pair, category, method, or condition valid, answer in terms of useful contrast:

```text
Good choices share enough structure that reuse is plausible,
but differ in one important requirement so the comparison is informative.
```

Generalize beyond experiments:

```text
Good examples share the same interface but differ in the behavior you want to test.
```

### Label Ownership

Answer:

```text
Yes/no. This label is defined by ...
The paper uses it as ...
In code, it would likely appear as ...
```

This is a common source of confusion because papers often reuse benchmark labels but rename conditions around them.

## Avoided Failure Modes

- Do not answer a provenance question with a mechanism-only explanation.
- Do not answer a pairing question with a similarity-only explanation.
- Do not answer a metric question without naming the atomic record.
- Do not answer an ordering question without showing a timeline.
- Do not answer a state question without saying what is currently stored or visible.
- Do not answer a label-ownership question without saying who defines the label.
- Do not assume the user's "is it X?" question is naive. Treat it as a precise probe into a possible ambiguity.
