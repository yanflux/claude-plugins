# Surfaces and materials

- Unless told otherwise, walls, floor and ceiling are **inert**: they stay at
  ambient temperature and absorb heat without ever warming. In a closed
  compartment or a long run that overstates heat loss to the walls and so
  understates gas temperatures.
- Use a **material-backed surface** (gypsum board, concrete, steel, glass) for
  the compartment boundaries when the user names the construction or when wall
  heating matters (flashover, long durations, small rooms). A typical lining:
  gypsum board 12.5–15 mm; a slab: concrete 0.1–0.2 m. Use materials from the
  catalog, with thicknesses from the user when given.
- The **fire surface** carries the HRRPUA (see `fire-size`); do not give a
  burning surface to walls or furniture the user only mentioned as geometry.
- Furniture or contents that are not burning are inert obstructions; model
  them only when they change the flow (large items, racks, partitions).
- Keep surfaces few and named for what they are (e.g. `gypsum_wall`,
  `burner`), so the user can review them.
