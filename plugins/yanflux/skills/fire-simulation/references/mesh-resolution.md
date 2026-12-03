# Mesh resolution and extent

- **Characteristic fire diameter** D* = (Q / (ρ∞ c_p T∞ √g))^(2/5). With ambient
  air this is D* ≈ (Q / 1110)^0.4 m for Q in kW: 100 kW → 0.38 m,
  500 kW → 0.73 m, 1 MW → 0.96 m, 5 MW → 1.83 m.
- **Resolution index** D*/δx should sit between 4 (coarse, acceptable for
  far-field smoke filling) and 16 (fine). Aim for about 10 near the fire:
  δx ≈ D*/10. check_deck reports the index and suggests cell counts.
- **Cost.** Halving δx gives 8× the cells and about 16× the run cost (the time
  step halves too). Do not refine past what the question needs.
- **Cells.** Keep cells near cubic (aspect ratio ≤ 2). Cell counts per axis
  are bounds extent / δx; round to whole cells so obstruction faces, vents and
  burners land on cell faces. An obstruction thinner than one cell still
  blocks flow (it snaps to a face), but its position snaps too.
- **Extent.** Cover the fire, the plume, and every region whose results the
  user wants. For a fire venting through a door or window to outside, extend
  the domain at least a few metres (about one opening height) beyond the
  opening, with open boundaries there, so the outflow is not forced by the
  boundary.
- **One mesh.** rusty_fire runs every deck on one mesh (see the Meshes section
  of the instructions): if the deck has several, they must share one cell size
  and tile a box.
