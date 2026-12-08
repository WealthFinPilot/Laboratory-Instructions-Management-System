# Building with an AI

*Français : [methode.md](methode.md). Back to the [README](../README.md).*

The project was built with Claude Code, Anthropic's coding agent. The split of roles is fixed from the start: **the AI
searches, reads, extracts, structures and generates; the expert judges**. The expert neither searches nor transcribes:
the answer is yes, no or correction. At run time, no language model is involved.

## The rules of the game

- **No normative value without reading the source.** A dimension, tolerance or threshold enters the reference workbook
  only after reading the document of the selected edition, cited as printed on its title page.
- **Keep what is written apart from what is interpreted.** Text of the standard, interpretation, laboratory convention
  and validated decision are stored separately; the AI proposes a clause, only the expert decides whether it applies.
- **Unknown does not mean no.** A condition without data leads to "missing information", never to a refusal.
- **The case grid does not come from the tree.** It is drawn from the variables of the standard and from real cases,
  then validated by the expert before the first replay: otherwise the tree would prove itself.

## One branch at a time, the same path

Each rule family follows the same path, turned into a reusable procedure (a Claude Code *skill*):

1. scoping and milestone contract;
2. targeted reading of the standards and inventory of clauses;
3. variable set and case grid, validated by the expert;
4. extraction of clauses and figures;
5. deterministic rules in the reference workbook, compiled into a decision table, proven equivalent to the SQL filter;
6. cross-check of the extractions by an independent agent;
7. witness files produced by the filter, then closure.

## Proof rather than claims

- **Milestone contracts.** Every major step has its acceptance criteria written *before* the work. At closure, an
  evaluator agent, which did not do the work and receives no narrative, confronts the files with the criteria and
  returns a verdict per criterion.
- **Cross-check.** A second agent rereads the extractions against the source documents. That is how cross-references
  missed by reading excerpts only were found; since then, a cross-reference is taken from the full paragraph.
- **Decision log.** Every arbitration is dated, numbered and carries the expert's sentence that settled it. A new
  instruction that contradicts a past decision is not applied silently: the conflict is shown, with the cases it
  affects.
- **Independent checks.** The check of the reference workbook holds its own copy of the schema; the equivalence proof
  compares two distinct computation paths over the whole grid.

## Tooled safeguards

- **Publication.** This repository is generated from the working repository, which stays private, from an allow-list;
  it is never edited by hand. Before each push, three checks: a search for forbidden terms and reproduced text of
  standards, a secret scan (gitleaks) on the workstation, then the same in continuous integration.
- **Confirmations.** Irreversible actions (push, deletion) go through *hooks* that ask for the expert's explicit
  approval.
