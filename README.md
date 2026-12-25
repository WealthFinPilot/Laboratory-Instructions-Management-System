# Laboratory Instructions Management System

**Telling the workshop where to cut, before it is too late.** A rules engine that turns a customer's request into
specimen sampling and machining instructions, each one backed by the clause of the standard that requires it.

> Personal project by Sébastien Oger, quality management system manager, born from his experience in an accredited
> testing laboratory. This repository tells the story of the project: the problem, the approach, the structure and
> the application. The code and the rules workbook remain private.
>
> The diagrams come in an interactive version: each **▶** link opens the page in your browser.
>
> *Version française : [LISEZMOI.md](LISEZMOI.md).*

In a laboratory, a LIMS is usually a *Laboratory Information Management System*: the software that records samples
and their results. This one manages something else: the **instructions**, that is, what must be done with a sample
*before* it is destroyed.

## A piece of steel arrives at the laboratory

A company makes steel plates for a bridge, or beams for a building. Before delivering, it must prove that its steel
lives up to its promise. To find out, you break a piece of it: that is the job of a **destructive testing**
laboratory.

| ![Coupons of various shapes: angle, bar, tube, plate](images/illustrations/1-coupon.png) | ![A round, dog-bone shaped specimen](images/illustrations/2-specimen.png) | ![The specimen placed in the thickness of the coupon, at a quarter of the thickness](images/illustrations/3-sampling.png) |
|:---:|:---:|:---:|
| **1. The coupon** | **2. The specimen** | **3. The sampling** |

1. **The coupon**: the sample the customer sends, cut from their product.
2. **The specimen**: the part machined out of the coupon, then pulled until it breaks (the **tensile test**) or
   struck by a pendulum (the **impact test**). Its shape and dimensions are set by a standard.
3. **The sampling**: the place in the coupon where the specimen is cut. This is not the operator's choice: the
   standards dictate it.

## Why the location matters

The same coupon does not give the same result depending on where the specimen is taken. Two examples among
dozens:
- **manufacturing leaves a direction**: a plate passed between rolls (rolling) does not behave the same way lengthwise
  and crosswise;
- **cutting leaves a mark**: some cutting techniques, such as the torch, heat and alter the metal near the edge.

The standards account for this: they say in which direction to take the specimen, and which strip to remove before
machining it.

| ![Rolling: the plate passes under a roll](images/illustrations/4-rolling.png) | ![Longitudinal: along the rolling direction](images/illustrations/5-longitudinal.png) | ![Transverse: across the rolling direction](images/illustrations/6-transverse.png) |
|:---:|:---:|:---:|
| **Rolling** | **Longitudinal** | **Transverse** |

| ![A cutting torch](images/illustrations/7-torch.png) | ![The strip heated by the cut, to be removed before machining](images/illustrations/8-torch-cut-edge.png) |
|:---:|:---:|
| **Torch cutting** | **The heated strip, to be removed** |

All of this is written in the standards. One still has to know which ones apply, in which edition, and in what order
to read them.

## Cutting is a one-way street

A destructive test destroys, by definition: that is normal, that is the job. But a specimen machined in the wrong
place, in the wrong direction or at the wrong size cannot be undone. The material is gone. What remains is to tell the
customer that a new coupon is needed, if one still exists, and that their delivery will have to wait.

Yet every coupon sets off a cascade of small decisions. Which product, which product standard, which test standard,
which edition? Which specimen shape, what size, given the thickness? At what depth, how far from the edges, in which
direction? Must a torch-cut edge be removed? Can the laboratory's machine hold this specimen? Did the customer ask for
something else, and are they entitled to? Put end to end, these decisions draw thousands of scenarios: the engine
counts 17,120 of them. And coupons arrive by the dozen every day.

There is room for error, even for an expert. And an **accredited** laboratory, audited on its ability to apply the
standards to the letter, has no right to error: its report carries its signature, and the customer relies on it to
deliver.

The good news: this colossal task is **deterministic**. For the same coupon and the same request, the standards always
give the same answer, provided you read all of them, in the right order, without skipping a line. A machine does that
better than a person in a hurry, as long as someone had the rigour and the patience to write the rules down for it.
That is what I did.

## Where the project fits

In a laboratory, a request goes through several steps: receiving, translating the request into technical directions,
preparing the specimens, testing, reporting. The project isolates one link, the **technical translation**: going from
"here is my coupon and what I want" to "here is what to cut, where, and why".

![The laboratory's chain of operations, from request to report](images/schemas/en/1-chaine-operations.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/1-chaine-operations.html)**: hover over or select a step to see
what it receives and what it produces.

The middle row is the link the project automates; the dashed line is the physical path of the coupon. The coupon and
the information do not travel together: the coupon can arrive at any step up to the technical translation, and the
information trickles in.

## The tool in use



The application runs in the browser, on the receiving desk tablet, in English or French. The screenshots follow a
fictitious mandate, that is, a customer order: three coupons (a plate, a tube, an H-beam) and four tensile tests. They
predate the impact test, which the engine now covers.

![Receiving: the shape of each coupon and the rebuilt shipment](images/captures/1-receiving.jpeg)

**1. Receiving.** The operator describes what is in front of them, in the order they observe it: the shipment, then
each coupon (its shape, dimensions and material), then the tests requested. If the customer's request is complete,
the screen **checks** it; otherwise it **completes** it: the coupon answers what the customer did not say, and the
customer is only asked what the coupon cannot tell.

| ![Coupons: heat, material, dimensions and parameters of each coupon](images/captures/2-coupons.jpeg) | ![Tests: for each coupon, the method, the number of specimens and their direction](images/captures/3-tests.jpeg) |
|:---:|:---:|
| **2. Coupons** | **3. Tests** |

**2 and 3. Coupons and tests.** For each coupon: its heat (the production batch of the steel), its material, its
dimensions; then, for each test, the test standard, the number of specimens and their direction.

![Instruction: 3D view of the extraction, specimen check, extraction and machining plan, sources](images/captures/4-instructions.jpeg)

**4. Instruction.** For each coupon × test pair, the engine gives its answer: a 3D view of the specimen inside the
coupon, its dimensioned sketch, the cutting and machining directions, and the clause of the standard behind each one.
It all goes to the workshop in a PDF report.

![Canva: a specimen refined by hand, without rerunning the mandate](images/captures/5-canva.jpeg)

**Canva.** A screen to refine a single test by hand, without rerunning the whole mandate: the same engine decides,
and a correction made on a coupon carries over to all its tests, after confirmation.

![The application: from the receiving tablet to the workshop report](images/schemas/en/3-reception.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/3-reception.html)**: the four entry steps, what the server
computes at each one, and what is recorded.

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
- **out of branch**: the case falls outside what the rules cover (another standard, another product);
- **expert judgment**: the standard leaves a choice that only a qualified person can make; the engine says why.

Three rules of discipline:
- **Unknown does not mean no**: a condition without data leads to "missing information", never to a refusal.
- **Data that cannot block the instruction is not a question**: it gets a default value, and the operator does not
  have to enter it.
- **80 %, not 100 %**: cover the cases that actually occur; the rest goes to expert judgment, with its reason.

Each point of the constellation below is a complete decision path: from the product shape and its standard to the
selected specimen, or to the outcome that stops it. The animation follows one request, question after question.

![Constellation of decision paths: one request followed question after question](images/schemas/en/2-constellation.gif)

**▶ [Open the interactive constellation](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/2-constellation.html)**: filter by test, turn the sphere,
select a point to read its path.

## How I know it is right

A decision engine that is wrong is worse than none: it is wrong with confidence. Proof is therefore part of the build.

![From the reference workbook to the file, with the proof running alongside](images/schemas/en/4-pipeline-preuve.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/4-pipeline-preuve.html)**: each step, what it reads, what it
produces, and where the proof cross-checks it.

- **A relational reference workbook, the only place of editing.** The rules live in a workbook of **27 tables**,
  each with its key; every row carries the expert's verdict. Their names (in French) tell their role:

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
- **17,120 compiled rules** from the trees: as many decision paths.
- **1,812 test cases**, validated by the expert before any run: 1,179 complete instructions,
  188 missing information, 352 out of branch, 93 expert judgments. This
  grid is built to cover the paths; it does not measure the real distribution of requests.
- **185 referenced clauses of standards** (designation, edition, section), and the laboratory conventions
  that close their choices.
- **57 automated tests** of the server and of the screen translation; the rules are proven on the grid.

## Sample output

[The instruction report for the fictitious mandate (PDF)](exemples/Report-temoin-En.pdf), produced by the
application: what the workshop receives, for the mandate of the screenshots. At the top, the status of the mandate;
then, coupon by coupon, the specimen to prepare, its directions, dimensions and sources. It is in English, like the
screenshots (the application also writes it in French), and cites the standards without reproducing their figures.

## AI to build it, never to decide

Built with Claude Code, a coding agent. The AI searches, reads, extracts and proposes: clauses of standards, rules,
code. The expert judges every clause, every rule and every case (yes, no, correction). At run time, no language
model: a deterministic SQL filter whose behaviour can be proven. The method in detail:
[building with an AI](docs/method.md).

## What this repository does not contain

- **The code.** The engine, the filter, the checks and the application remain private. This repository shows their
  structure, approach and output.
- **The rules workbook.** The names of its tables and the decision paths of the constellation are shown; the workbook
  itself, its clauses, its justifications and its test cases remain private.
- **The text of the standards.** ASTM and CSA standards are licensed: the project cites the designation, edition and
  section of each clause; it reproduces no text and no legible figure.
- **No customer data.** The mandate and the cases are fictitious or built to cover the paths.

## Limits

- Tensile and impact tests only; the other tests (hardness, bend, chemical analysis) are planned on the screen, not yet
  in the rules.
- Rebuilding the mandate is guided entry, not automatic reading of the customer's request.
- Whatever the rules cannot decide goes to expert judgment: by design.

## Licence

Text, diagrams, illustrations, screenshots and samples: [CC BY 4.0](LICENSE), Sébastien Oger. The standards cited
remain the property of their publishers (ASTM International, CSA Group).
