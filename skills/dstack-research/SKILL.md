---
name: dstack-research
description: Investigate a question, compare hypotheses, or verify a claim using sources, code, or experiments. Use for evidence-backed research and follow-up studies before deciding what to build.
---

# Research a question

## Define the decision

- State the question and what evidence would change the recommendation.
  Check prior work first. On a follow-up, say what changed since the last round.
- Identify the baseline, available evidence, and limits on sources, time, or cost.
  Start with the cheapest check that could settle the question.

## Run focused investigations

- Answer narrow questions directly. For independent studies, prioritize the
  ones that could invalidate the rest. Run only the requested round.
- When available and authorized, use separate threads for studies worth
  revisiting and short-lived agents for focused checks. Honor model and effort
  choices. Only switch to an approved fallback and disclose the change.
  If working solo, say so when independence matters.
- Give each researcher a self-contained question, inputs, constraints, and
  evidence to return. Keep other researchers' conclusions out of the brief.
  Ask them to work independently without spawning more agents.
- A research assistant can check data quality or reproduce a key result.
  Keep shared downloads and rate limits under one owner's control. Reuse local
  data first. Give parallel writers separate output paths.
- Respect access limits. Keep private material out of public searches.
  Get permission before paid or bulk collection, commits, or changes to live systems.

## Check the evidence

- Trace important claims to sources, code, or reproducible results. Check dates,
  definitions, missing data, and whether the comparison uses the same baseline.
- For experiments, decide how to judge success before tuning. Separate exploration
  from validation. Check whether information was available at decision time.
- Verify the finding most likely to change the decision. Reproduce it when
  possible. If studies disagree, explain which assumption drives the difference
  or leave it open. Agreement alone doesn't prove a claim.

## Report the decision

Lead with a recommendation in plain English. Use short bullets for the strongest
evidence, limitations, and what would change your mind. Link sources or artifacts
and include enough detail to repeat key checks. Negative results are useful.

Recommend whether to build, run a specific follow-up, wait for missing evidence,
or stop. Leave implementation to a separate request unless already authorized.
For longer studies, summarize each round in the thread or existing report.
Include completed work, open questions, and the next check.
