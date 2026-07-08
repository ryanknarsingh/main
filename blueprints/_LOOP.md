# THE BATCH LOOP (session control — not a blueprint)

Work through the entire backlog one blueprint at a time:

1. Pick the next backlog item that does NOT yet have a file in ./blueprints/.
2. Write its blueprint using the exact template (./blueprints/_TEMPLATE.md), grounded in the real inputs, addressed to the cheap builder model by name, cold-start.
3. Save it to ./blueprints/<short-slug>.md.
4. Show the blueprint, then report: which item just finished, how many remain, which item is next.
5. Wait for `continue`. On `revise`, fix the current one first, then wait again. On `skip`, move on and note it.
6. If something is missing for the CURRENT item, ask just for that item. Do not guess, do not skip ahead.
7. When no items remain, stop and give a summary table: item, builder model, blueprint file, any ASSUMPTION made, any item skipped or flagged.

One at a time, confirm after each. Never dump all blueprints silently.

Resume rule: an item is finished iff its file exists in ./blueprints/. On resume, diff the backlog against ./blueprints/ and pick up at the first missing item.
