---
id: "prog:planted-clique-conjecture"
type: program
slug: "planted-clique-conjecture"
title: "Planted Clique Conjecture"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/planted-clique-conjecture/"
repo: "https://github.com/AIignment/planted-clique-conjecture"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Planted Clique Conjecture

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/planted-clique-conjecture/)

For every fixed real alpha with 0<alpha<1/2, set k_n=floor(n^(1/2-alpha)). Sample a uniform k_n-subset S of n labeled vertices, put every edge inside S, and independently include each other edge with probability1/2. There is no randomized algorithm running in time polynomial in n that, given this graph, outputs exactly S with probability tending to1 as n tends to infinity, over S, remaining edges and its internal coins. Algorithms may depend on the fixed alpha but receive no advice depending on n.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/planted-clique-conjecture/pm-131-formalize|Formalize Planted Clique Conjecture in Lean 4]] `verified` · w20
- [[programs/planted-clique-conjecture/pm-131-frontier|Map barriers, subcases & attack frontier for Planted Clique Conjecture]] `verified` · w30

<!-- agihome:end -->

## Notes
