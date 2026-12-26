# Secure Policy and Risk Intelligence (SPRI)

SPRI is an independent prototype for AI decision assurance. It keeps the reasons, conditions and evidence behind an AI approval, so the approval can still be explained after things change.

**Status, December 2026:** independent prototype, tested with synthetic data. A controlled pilot is in preparation. It has no customers yet and has not had an independent review.

## The problem

An organisation approves an AI tool. Later the policy changes, the supplier updates the model and the person who signed moves on. Someone then asks why the tool was approved, on which evidence, and whether the approval still holds. The answers are often spread across emails, folders and memory.

## How it works

1. **Register:** name the AI use, its owner and its purpose.
2. **Review:** a named person records findings and the evidence read.
3. **Decide:** someone with authority approves, refuses or sets conditions.
4. **Prove:** the decision is kept with the exact evidence versions it relied on.
5. **Reassess:** when something changes, a person looks again and a new decision links back to the old one.

A person makes the judgement at every stage.

## Controls

- PostgreSQL row level security separates organisations.
- Each decision points to exact document versions.
- Completed decisions cannot be edited through the app.
- The record shows whether the decision maker confirmed it personally.

## My role

Founder and Product Lead since July 2026. I lead the research, scope, requirements, acceptance tests and development. Much of the code was written with AI coding tools, which I directed and reviewed.

## Tested, proposed and not claimed

- **Tested in the prototype:** the five stages, separate organisations, evidence versions, personal confirmation, linked decisions, and recovery of data and files.
- **Proposed:** secure hosting for outside users, safe handling of customer evidence and a controlled pilot.
- **Not claimed:** paying customers, legal compliance decisions or cryptographic proof.

[Case study](https://justicekennymomoh.github.io/work/spri.html)

## Source code

The application source is private. This repository is an overview only. It contains no source code, credentials, private configuration or customer information.
