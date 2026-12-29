# The rules and their proof

*Français : [regles.md](regles.md). Back to the [README](../README.md).*

## How it decides

> The standard opens a solution space. The laboratory's limits narrow it. Its preference picks a point in it.
> The customer may impose another point, as long as it stays inside the space.

| Reality | Treatment in the engine |
|---|---|
| Requirement of the standard | Rule, node of the decision tree |
| Laboratory limit (machine capacity) | Declared convention and threshold |
| Laboratory preference (throughput, customer material) | Convention that closes a choice the standard leaves open |
| Customer request | Prevails if it stays inside the space, otherwise expert judgment |
| Recommendation of the standard | Displayed, never enforced |
| Ambiguity of the standard | Decision written once and for all, or case-by-case judgment |

For each coupon and each test, the engine returns one of four outcomes, never an approximate answer:
- **complete instruction**: what to cut, where, how, and why;
- **missing information**: which one, and who must provide it (the customer, or a laboratory measurement);
- **out of branch** (out of scope): the case falls outside what the rules cover (another standard, another product);
- **expert judgment**: the standard leaves a choice that only a qualified person can make; the engine says why.

Three rules of discipline:
- **Unknown does not mean no**: a condition without data leads to "missing information", never to a refusal.
- **Data that cannot block the instruction is not a question**: it gets a default value, and the operator does not
  have to enter it.
- **80 %, not 100 %**: cover the cases that actually occur; the rest goes to expert judgment, with its reason.

Each point of the constellation below is a complete decision path: from the product shape and its standard to the
selected specimen, or to the outcome that stops it. The animation follows one request, question after question.

![Constellation of decision paths: one request followed question after question](../images/schemas/en/2-constellation.gif)

**▶ [Open the interactive constellation](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/2-constellation.html)**: filter by test, turn the sphere,
select a point to read its path.

## How I know it is right

A decision engine that is wrong is worse than none: it is wrong with confidence. Proof is therefore part of the build.

![From the reference workbook to the file, with the proof running alongside](../images/schemas/en/4-pipeline-preuve.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/4-pipeline-preuve.html)**: each step, what it reads, what it
produces, and where the proof cross-checks it.

- **A relational reference workbook, the only place of editing.** The rules live in a workbook of **27 tables**,
  each with its key; clauses, decisions and test cases carry my verdict. Their names (in French) tell their role:

  | Domain | Tables |
  |---|---|
  | The standards, their editions, the products they cover, their clauses and their cross-references | `Documents`, `Formes`, `DocumentFormes`, `Specifications`, `Elements`, `Renvois`, `NombresVerifies`, `Sources` |
  | The rule families, the questions they ask, their allowed answers and their thresholds | `Essais`, `Branches`, `BrancheFormes`, `BrancheDocuments`, `Variables`, `BrancheVariables`, `Valeurs`, `Seuils`, `Recommandations` |
  | The decision tree, its conditions, the specimens, their dimensions, their justifications and their illustrations | `Decisions`, `Transitions`, `Conditions`, `Configurations`, `CotesEprouvettes`, `Justifications`, `BlocsInstructions`, `Inclusions`, `Illustrations` |
  | The grid of test cases, each with its expected outcome | `Cas` |

- **A compilation.** Each tree is flattened into a decision table: one row per path, with its conditions and outcome.
- **A deterministic SQL filter.** From a request written as "variable = value", a database query pulls a test's file
  from the decision table: outcome, specimen, directions, sources. No randomness: same request, same answer.
- **An equivalence proof.** On every case of the grid, the filter returns the same outcome, the same path, the same
  directions and the same sources as a direct walk of the tree, computed another way; and no rule overlaps another.
- **A check that is itself tested.** Errors are planted on purpose (a duplicated rule, a changed outcome) and the proof
  must report them: a check that misses a known error proves nothing.

## In numbers

- **16 rule families**, 11 for the tensile test and 5 for the impact test:
  - tensile: plates, shapes and bars covered by ASTM A6/A6M-24a; ASTM A370-24 alone, and its tubes; ASTM E8/E8M-25
    (metals other than steel and stainless), and its tubes; CSA G40.20/G40.21-13 for plates, shapes, bars and hollow
    structural sections;
  - impact (Charpy V-notch): ASTM A370-24 with E23-25, and its tubes; CSA G40.20/G40.21-13, and its round hollow
    sections; ASTM A6 products through ASTM A673/A673M-17.
- **45 input variables**, each qualified per family: mandatory, optional with a default value, or derived
  by the rules; and by source: the customer, the laboratory's measurement or its observation at receiving.
- **17,120 compiled rules** from the trees: as many decision paths. 10,478 paths out of 17,120, about 61%, say
  when to stop, and why: out of scope, missing information or expert judgment.
- **1,812 test cases**, which I validated before the engine first ran on them: 1,179 complete instructions,
  188 missing information, 352 out of branch, 93 expert judgments. This
  grid is built to cover the paths; it does not measure the real distribution of requests.
- **185 referenced clauses of standards** (designation, edition, section), 181 of them judged so far,
  and the laboratory conventions that close their choices.
- **57 automated tests** of the server and of the screen translation; the rules are proven on the grid.

## What this repository does not contain

- **The code.** The engine, the filter, the checks and the application remain private. This repository shows their
  structure, approach and output.
- **The rules workbook.** The names of its tables and the decision paths of the constellation are shown; the workbook
  itself, its clauses, its justifications and its test cases remain private.
- **The text of the standards.** ASTM and CSA standards are licensed: the project cites the designation, edition and
  section of each clause; it reproduces no text and no legible figure.
- **Customer data.** The mandate shown is fictitious.
