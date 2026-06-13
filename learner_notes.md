# Integration 9A — Query Suite Notes

## Q1 — Authors at NeurIPS

**Intent:** Find every author who has at least one paper published at NeurIPS.

**Result:** 17 authors.
- :author000
- :author001
- :author100
- :author004
- :author111

## Q2 — Papers per topic

**Intent:** Count how many papers are assigned to each research topic.

**Result:** 24 topic groups; first 5 rows:
- :topic_question-answering — 3
- :topic_language-models — 6
- :topic_vision-transformers — 8
- :topic_summarization — 3
- :topic_reinforcement-learning — 4

## Q3 — Canonical coauthor pairs

**Intent:** Identify unique unordered pairs of authors who collaborated on at least one paper.

**Result:** 215 canonical pairs; first 5 rows:
- :author000, :author001
- :author000, :author100
- :author000, :author004
- :author000, :author111
- :author000, :author039

## Q4 — Papers and DOIs

**Intent:** List every paper while preserving DOI values where the optional DOI is available.

**Result:** 80 papers; first 5 rows:
- :paper000 — 10.1000/p000
- :paper001 — unbound
- :paper002 — unbound
- :paper003 — 10.1000/p003
- :paper004 — unbound

## Q5 — Prolific authors (ASK)

**Intent:** Check whether the graph contains any author with more than 10 papers.

**Result:** true.

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Build a graph of authored-by relationships for papers published in 2023.

**Result:** 31 triples emitted.

## Q7 — Top 5 most-cited

**Intent:** Rank papers by their stored citation count and return the five highest-cited papers.

**Result:** Top 5 rows:
- :paper063 — 485
- :paper043 — 475
- :paper004 — 473
- :paper007 — 470
- :paper048 — 470

## Q8 — "Hinton" via SKOS

**Intent:** Find authors whose SKOS preferred or alternate label exactly matches "Hinton".

**Result:** 2 authors.
- :author000 — skos:prefLabel
- :author007 — skos:altLabel
