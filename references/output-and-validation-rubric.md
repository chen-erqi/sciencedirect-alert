# Output And Validation Rubric

Use this reference only when you need a stable schema or a stricter experiment label.

## Recommended default columns

| Column | Use when |
|---|---|
| `#` | almost always |
| `Title` | always |
| `Chinese one-line summary` | default summary field |
| `Innovation point` | user asks for novelty, contribution, or what is new |
| `Experiment label` | user asks whether there is a real experiment, test, or validation |
| `Abstract translation` | only when explicitly requested or when the user wants full abstract-level Chinese content |
| `Link` | when the user asks for ScienceDirect or DOI links |

## Experiment label rubric

### Yes

Use `Yes` when the paper clearly includes physical or empirical testing such as:
- bench or prototype experiments
- material or device fabrication and testing
- combustion, engine, reactor, or battery tests
- field measurements collected by the authors
- laboratory proof-of-concept experiments

### Partial

Use `Partial` when the paper uses evidence beyond pure simulation, but not a full physical experiment:
- hardware-in-the-loop
- survey or choice experiment
- questionnaire plus measurements
- public measured datasets
- operational plant or market data
- concept verification without a full deployment

### No

Use `No` when the visible evidence points to:
- numerical simulation
- optimization
- theoretical derivation
- algorithm design with synthetic validation
- systems modeling
- lifecycle or scenario analysis without a new physical experiment

### Review

Use `Review` for review, perspective, or framework-integration papers.

## Innovation-point prompts

Good innovation-point phrasing usually starts from one of these:
- "Introduces a ..."
- "Proposes a ..."
- "Builds a unified framework that ..."
- "First to combine ..."
- "Extends prior work by ..."
- "Uses ... as the central decision variable"

Avoid:
- vague praise
- repeating the title with no added meaning
- claiming "first" unless the paper or abstract clearly signals that
