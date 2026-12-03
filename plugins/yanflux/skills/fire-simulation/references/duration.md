# Simulated duration

- Set the end time to cover **the event the user cares about**, not an
  arbitrary round number:
  - a growing design fire: the time to peak (√(peak / α) for a t² fire) plus
    a period of steady burning, usually 2–5 minutes, so the smoke layer and
    temperatures settle;
  - a steady fire: until the quantities of interest stop changing, often
    300–600 s for a single room;
  - egress / tenability: at least the required safe escape time the user names,
    with margin;
  - detector or sprinkler activation: until activation plus a short margin.
- If the user gives a duration, use it exactly.
- Cost scales linearly with the simulated time; a deck at 1200 s costs twice
  one at 600 s. Do not pad it without reason.
- Begin at 0 unless the user asks otherwise.
