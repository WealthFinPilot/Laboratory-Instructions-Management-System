# Laboratory Instructions Management System

A rules engine that turns a customer's testing request into cutting and machining instructions, each backed by its standard.

Find this project on my portfolio: **[Laboratory Instructions Management System](https://sebastienoger.ca/projets/lims/)**

![The instruction screen: the specimen in 3D inside a steel tube, its dimensions, the steps and their sources](images/captures/4-instructions.jpeg)

**[Try the application](https://lab-operation-app.sebastienoger.ca/?langue=en)** ·
**[Explore the decision paths](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/2-constellation.html)** · [Version française](LISEZMOI.md)

**17,120 decision paths** · **1,812 test cases** · **16 rule families**

## The problem

A steel plate meant for a bridge arrives at a testing laboratory. To prove that the steel keeps its promise, a small part
is machined out of it, then pulled until it breaks. That part is the *specimen*.

![The specimen drawn inside the block of steel, at a quarter of its thickness](images/illustrations/3-sampling.png)

Where it is cut changes the result. Rolled steel does not have the same strength lengthwise and crosswise; a torch alters
the metal near the edge. The standards therefore set the place, the direction and the size, across several documents that
refer to one another.

A specimen cut in the wrong place cannot be undone: the material is gone, a new piece is needed, and the delivery waits.

## The solution

At the receiving desk, the operator describes the piece and the tests requested. The engine reads the rules and returns
one of four answers:

| Answer | What it says | Decision paths |
|---|---|---:|
| **Complete instruction** | what to cut, where, how, and which clause requires it | 6,642 |
| **Out of scope** | the rules do not cover this case | 5,102 |
| **Missing information** | what is missing, and who can provide it | 5,038 |
| **Expert judgment** | the standard leaves a choice to a qualified person | 338 |
| **Total** | | **17,120** |

**10,478 paths out of 17,120, about 61%, say when to stop, and why.** The engine also recognizes what it
must not answer.

Each point of light below is one complete decision path. The animation follows a single request, question after question,
until one path remains.

[![The constellation of decision paths: one request followed question after question](images/schemas/en/2-constellation.gif)](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/2-constellation.html)

**▶ [Open the interactive constellation](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/2-constellation.html)**: play a scenario, turn the sphere,
select a point to read its path.

The workshop receives a PDF report: [see an example](exemples/Report-temoin-En.pdf). The
[full story](docs/story.md) and the [screens, one by one](docs/screens.md) have their own pages.

## My role

- I isolated the step to automate, from the customer's request to the workshop's instruction, and set its limits.
- I judged the clauses and rules the AI proposed, and settled the points the standards leave open.
- I validated the 1,812 test cases, each with its expected answer, before the engine first ran on them.
- I tested the application and had it corrected.

Claude Code, a coding agent, searched the standards, extracted the clauses and wrote the code.
[How we worked](docs/method.md). It does not take part in the answers: the application runs without a language model.

## How it is built

The rules live in an Excel workbook, the only place where they are edited. A Python program flattens the decision trees
into a table, one row per path. An SQL query then finds the row that matches the request: same request, same answer.

The [interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/4-pipeline-preuve.html) details each step.

## How it is verified

- **Two computations, one result.** On every test case, the SQL query and a direct walk through the decision tree must give
  the same answer, the same path and the same sources.
- **Checks that are tested too.** Errors are planted on purpose; the proof must find them.
- **Nature of the data.** The order shown is fictitious. The test cases cover the paths; they do not measure how often each
  request occurs in real life.

[The rules, the numbers and the proof in detail](docs/rules.md).

## Limits

- The rules cover tensile and impact tests, for the ASTM and CSA standards listed in [the detailed page](docs/rules.md).
- The customer's request is entered with guidance; it is not read automatically.
- The screenshots show tensile tests; the application now also covers impact tests.
- This repository presents the project. The code, the workbook and the text of the standards stay private.

## Contact

[Sébastien Oger on LinkedIn](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382)

Text and images: [CC BY 4.0](LICENSE). The standards cited belong to their publishers, ASTM International and CSA Group.
