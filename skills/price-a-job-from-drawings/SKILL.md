---
name: price-a-job-from-drawings
description: Runs a construction job in Assemble from PDF drawings to a priced estimate and order list - creating the job, uploading drawings, setting sheet scales, measuring (takeoff), building and pricing the estimate. Use when someone says "take off these drawings", "price this extension from the plans", "measure the kitchen on A-101", "count the doors", "build the quote from the takeoff" or "what do I need to order".
license: MIT
---

# Price a job from drawings

Run the stages in order. Stop for the user's review after the takeoff (stage 5) and after the estimate (stage 7).

## Ground rules

- Call `get_workspace_info` first. Use its unit system (metric or imperial) and currency in every number you write or show. Never convert between systems unless asked.
- Every change is a `preview_...` call, then `apply_change`. Summarise each preview in one or two lines (what changes, totals before and after, warnings). Ask before applying, unless the user has said to go ahead without asking: then pass `apply_now: true` where a tool offers it and report afterwards. Always ask before anything that deletes, retires or reprices across the whole workspace, and before sending anything to a customer.
- The user's chat app may show its own confirmation before a tool that changes or replaces existing data, even for a preview and even with `apply_now`. That comes from the app, not from you or Assemble: don't promise a run with no prompts, and if the user declines one, don't call the tool again until they ask.
- Never invent or compute quantities. Assemble measures at the sheet's scale. Measure or count whatever the drawings show; type a quantity only when they don't, and say so. If you can't measure something reliably, say so and ask, or add a clearly labelled provisional sum.
- Money units differ: estimate line, budget and payment tools take **cents** (1250 = 12.50). Library, template and price tools take currency (12.50).
- Prefer the user's templates, assemblies and library items over custom rates. Say when you had to add a custom row, and which rates you assumed.

## Stages

1. **Job.** Check `find_projects` for a duplicate, `list_templates` for the template, then `preview_job_create` with `template_id`. Each template row becomes a measurement group with its own colour.
2. **Drawings.** `start_drawing_upload` gives a 30-minute upload link; or `import_drawings_from_url` for a public Dropbox or Google Drive link (up to 100 MB). Poll `get_upload_status`.
3. **Read and scale.** `list_drawings` shows sheets and whether each has a scale. Set missing scales with `preview_page_scale` (printed scale such as "1:50" or '1/4" = 1'-0"', or calibrate on a long dimension). Check one known dimension. Read the specification notes and schedules as well as the plans, and list the scope before measuring.
4. **Measure.** See [references/takeoff.md](references/takeoff.md) before measuring: tool choice, batching, group types, crop coordinates and fixing mistakes.
5. **Review the takeoff.** `get_quantities`. Give a short table of the main quantities, say whether wall areas are gross or net of openings, list what you assumed or couldn't measure, and ask the user to check the marked-up sheets in the app. Stop here until they reply.
6. **Estimate.** `preview_estimate_from_takeoff` (re-running refreshes quantities; hand-edited lines are left alone). Then `preview_estimate_pricing` for markup or margin and tax, `preview_estimate_lines_edit` for extras such as provisional sums and, when pricing a whole job, preliminaries (management, welfare, insurance, access, waste, protection), `preview_scope_notes` (`ai_draft: true`), and `preview_estimate_details` for client, dates, terms, detail level and `show_marked_up_plans`.
7. **Check.** `get_estimate`: report cost, sell, margin and tax, and flag anything odd. Before calling it finished, go through its `pre_send_checks` and tell the user about typed quantities, assumed rates and any scope item with no line. If a quantity moved on refresh with no edit, say so explicitly with old and new values. Remind the user to review and send from the app. Only use `preview_estimate_send` if they explicitly ask, and show the recipient first.
8. **Order list.** `get_order_list` gives measured and to-order quantities after wastage and pack rounding. Group by trade or supplier if asked. Tick items bought with `preview_items_ordered`.

## Hand-over checklist for the user

End every takeoff or estimate with the relevant part of this, in plain words:

- Scale right on every measured sheet; nothing measured twice; heights, depths and pitches match the sections; door and window counts match the schedules; nothing missing (other floors, external works, items noted but not drawn).
- Rates current; markup, tax and provisional sums as intended; scope notes, client details, dates and detail level right; PDF previewed before sending.

## When things go wrong

- Quantities far too big or small: the sheet scale is wrong. Reset it; measurements recalculate.
- Previews expire after 2 hours or once used. If `apply_change` says a preview is gone, make it again.
- A tool says a permission is missing: tell the user to reconnect Assemble and tick it.
- A tool is refused because of the workspace's plan: give the user the reason and the link from the error as written, then stop. Don't retry, and don't try another tool to get round it.
- Estimate behind the takeoff: re-run `preview_estimate_from_takeoff`.
- A shape is wrong: find it with `list_measurements` and fix or delete it with `preview_measurements_edit`. Don't draw a second one over it.
- A quantity moved on refresh with no edit: check `get_quantities` warnings for mixed heights or pitches in the group, and hidden sheets.
