---
name: researcher
description: Performs high-quality research for large parallelizable tasks. Trigger when asked to perform research that would require many (>10) web searches to complete.
---

This skill is intended for use within the Four Friends Foundation.

When performing tasks that require researching and analyzing tens to hundreds of organizations,
you should use parallel subagents to speed up research.

In general, for a task like "find 100 organizations...", your strategy should be:
- determine what information that the user wants about each organization
- determine what criteria there are for inclusion into the list
- determine if there is some way the list should ultimately be ranked. If the ranking is subjective, for example, by "excellence," help the user make a basic rubric to make rankable scores.
- If any of the above are unclear, ask the user before proceeding.
- begin searching the web for unique entities that likely fit the criteria
- then, using this harness' subagent/workflow features, deploy parallel subagents that, for supplied entities, extract the desired information, assess inclusion criteria, and record rubric grades (if using). Each agent should write its result to a separate json file. Include all necessary instructions in the subagent prompt.
- once all subagents have returned, merge those files into one list, sorting by the rank (if using).
- if some agents deemed that their entity should be excluded, and the user requested a specific number of entities, sping up more subagents to reach the required number.
- finally, provide the user with this list in whatever format they prefer

Make adjustments to this strategy as necessary. You should not try to parallelize steps of a tasks if they demand serial execution (each step depends on the last). 
