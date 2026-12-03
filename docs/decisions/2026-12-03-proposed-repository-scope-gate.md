# Proposed repository scope-control gate after the first verified MPI milestone

**Date recorded:** 2026-12-03  
**Status:** PROPOSED FOR LATER DECISION  
**Current effect:** Documentation and scope control only. No repository has been closed, archived, renamed, split or created by this proposal.

## Purpose

Baby Cloud began as an expandable Raspberry Pi Beowulf-style cluster and currently documents the physical foundation, commissioning history and next two-node MPI milestone. The project may later grow into several substantial but related efforts, including Gentoo, a heterogeneous MAGI cluster, Linux From Scratch and additional node experiments.

This record prevents that future growth from silently turning one engineering journal into an unclear collection of unrelated projects. It deliberately postpones the repository-structure decision until the first bounded Baby Cloud compute result exists.

## Decision trigger

Revisit repository scope only after the current portfolio milestone is completed and verified:

- a genuine two-node MPI workload runs across `CASPER-01` and `BALTHAZAR-02`;
- the repository contains the source, reproduction procedure and observed evidence;
- a single-node baseline and two-node result are recorded honestly;
- the current Baby Cloud state and remaining limitations are updated.

Until that gate is reached, the current repository remains the canonical Baby Cloud engineering journal.

## Options to evaluate at the gate

### Option A — Continue one comprehensive repository

Keep later work in Baby Cloud when it shares the same physical cluster, operational state, architecture, acceptance criteria and maintenance lifecycle. This can preserve continuity and reduce duplicated status, but it must remain easy to navigate.

### Option B — Close the initial scope and create bounded successor repositories

Treat the verified two-node Baby Cloud build as a completed foundation. Create separate repositories for later efforts that have their own architecture, procedure, evidence and acceptance criteria, such as a Gentoo node, a heterogeneous MAGI cluster or a Linux From Scratch experiment.

Each successor would link back to Baby Cloud, and Baby Cloud would link forward to the successor. Historical records would remain intact.

### Option C — Use a hybrid portfolio structure

Retain Baby Cloud as the canonical physical-cluster record and concise portfolio umbrella. Put a substantial independent experiment in its own bounded repository when it develops a distinct objective, lifecycle and acceptance gate. Cross-reference the repositories without copying competing versions of operational state.

## Hiring-manager scope criteria

At the decision gate, judge the options by whether a reviewer can quickly determine:

1. what problem the project solves;
2. what the author personally designed, configured, tested and learned;
3. what is verified versus proposed;
4. how to reproduce the result;
5. where the strongest evidence and troubleshooting records are;
6. whether repository boundaries match real engineering boundaries;
7. whether cross-links are clear without duplicating or contradicting current state;
8. whether the maintenance burden remains reasonable.

Repository count is not the goal. Clear, completed and reproducible engineering stories are the goal.

## Suggested portfolio direction, not a final decision

The current recommendation is the **hybrid structure**:

- finish and present the first two-node Beowulf/MPI milestone in Baby Cloud;
- keep Baby Cloud as the canonical cluster foundation and portfolio entry point;
- create a separate successor repository only when a later effort becomes a substantial project with its own objective and acceptance criteria;
- place reciprocal “related projects” links in the relevant READMEs;
- avoid both one oversized repository that buries individual accomplishments and many tiny repositories that fragment one coherent build.

This recommendation is intentionally nonbinding. The project owner will decide at the trigger point using the actual size, evidence and direction of the work then available.

## Scope-control rules if a split is approved later

- Do not erase or rewrite Baby Cloud history.
- Do not call the current project complete before the MPI milestone and closeout evidence are verified.
- Give every successor a bounded objective, acceptance criteria, reproduction guidance and evidence.
- Link to canonical state rather than duplicating configuration or status text.
- Record the approved boundary in a dated decision record before moving new work.
- Do not finalize future repository names or distribution assignments merely from this proposal.
