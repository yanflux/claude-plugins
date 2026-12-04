---
name: fire-simulation
description: Build, check, run and read fire simulations on YanFlux (FDS physics on cloud GPUs). Use when the user wants a fire, smoke or tenability simulation of a room, building or compartment, wants an FDS deck written, checked or run, or asks about the results of a YanFlux run.
---

# Fire simulation on YanFlux

You drive YanFlux through its MCP tools (`yanflux` server). Runs cost the user
real credits, so check before you spend and never submit a deck `validate`
rejects.

## Workflow

1. **Learn the format once.** Call `get_schema` for the solver-JSON deck format
   and `get_capabilities` for what the solver supports. If the user hands you an
   FDS file, `import_fds` converts it to solver JSON and lists what did not carry
   over; tell the user about those warnings.
2. **Design the deck.** Work through the checklist below. When you are unsure
   of a number, call `design_guidance` with a topic, or read the matching note in
   [references](references/): do not guess.
3. **Validate.** `validate` is free and takes the deck in either form
   (`scenario` or `fds`); an FDS deck is imported first and its
   `import_warnings` list what did not carry over. Fix every error and every
   warning that matters (an under-resolved fire, missing outputs), then validate
   again. Its `estimate` gives the expected credits and wall time.
4. **Agree the spend.** Tell the user the estimate and get a yes before the
   first run. Pass `max_credits`, the most this run may reserve: a little above
   the estimate's `reserve_credits`, never more than the user agreed to.
5. **Submit.** `submit_run` with the deck inline (`scenario` or `fds`, plus a
   `name`) saves it as a scenario the user can open in the YanFlux builder, then
   starts the run. To re-run a saved deck, pass its `scenario_version` instead of
   uploading it again.
6. **Wait.** Poll `get_status` every 15 to 60 seconds; a run is `queued` while a
   GPU starts, then `running` with a `fraction` done. Tell the user roughly how
   long it has left rather than polling silently for a long time.
7. **Read the results.** `get_results` returns the summary, the timeline of
   events, and each device's minimum, maximum (with its time) and final value.
   Ask for `include_series` when you need the curves. Answer the user's question
   from these numbers, and say which device each number came from.

`cancel` stops a run you no longer need; unused reserved credits come back.
`list_runs` finds earlier runs.

## Design checklist

- **Fire:** a burner sized from the peak heat release rate (area = HRR /
  HRRPUA), on an obstruction top or a floor vent where the fire is; a t² ramp
  when the user names a growth rate. If the user gave no HRR, ask.
- **Mesh:** cell size near D*/10 (D*/δx between 4 and 16); one mesh covering
  the fire, the plume and every region asked about.
- **Openings:** each door, window or vent the user mentions opens to outside;
  a room with no open face is a sealed box.
- **Outputs:** a device or slice for each quantity asked about, where it answers
  the question (1.8 m above the floor for tenability, under the ceiling for
  detection).
- **Time:** the end time covers the event asked about, for example growth to
  peak plus a period of steady burning.

## Errors

A refused tool call says why: `insufficient_scope` means the access token lacks
a scope (it needs read, author and run), `credit_cap_exceeded` means the run
would pass `max_credits` or the token's own lifetime cap, `insufficient_credits`
means the account needs a top-up, and `rate_limited` says when to retry. Report
these to the user instead of retrying with a larger budget.
