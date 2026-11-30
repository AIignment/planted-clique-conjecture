---
id: "pm-131-formalize"
type: step
program: "planted-clique-conjecture"
title: "Formalize Planted Clique Conjecture in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/planted-clique-conjecture/#step-pm-131-formalize"
tags:
  - agihome/step
  - agihome/program/planted-clique-conjecture
  - agihome/status/verified
---

# Formalize Planted Clique Conjecture in Lean 4

Program: [[programs/planted-clique-conjecture/index|Planted Clique Conjecture]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Planted Clique Conjecture: For every fixed real alpha with 0<alpha<1/2, set k_n=floor(n^(1/2-alpha)). Sample a uniform k_n-subset S of n labeled vertices, put every edge inside S, and independently include each other edge with probability1/2. There is no randomized algorithm running in time polynomial in n that, given this graph, outputs exactly S with probability tending to1 as n tends to infinity, over S, remaining edges and its internal coins. Algorithms may depend on the fixed alpha but receive no advice depending on n.

## Dependencies

### Unlocks

- [[programs/planted-clique-conjecture/pm-131-frontier|Map barriers, subcases & attack frontier for Planted Clique Conjecture]]

<!-- agihome:end -->

## Notes
