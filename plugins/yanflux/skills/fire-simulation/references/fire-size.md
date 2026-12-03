# Sizing the fire

- **Peak heat release rate (HRR, kW)** comes from the user. If they give none,
  ask; do not invent one. Order-of-magnitude references for a design fire when
  the user asks for "a typical" item: wastebasket 50–150 kW, upholstered
  armchair 0.5–2 MW, sofa 2–3 MW, office workstation 2–6 MW, passenger car
  4–8 MW, retail or storage fires 5–20 MW or more. Say which figure you used.
- **Burner area** follows from HRR per unit area (HRRPUA, kW/m²):
  area = HRR / HRRPUA. 500–1000 kW/m² suits most furnishing and design fires;
  pool fires run 1000–2500 kW/m². A burner much smaller than D* (see
  `mesh-resolution`) is a point source the grid cannot resolve.
- Put the fire on the **top face** of a burner obstruction (or a vent on the
  floor), at the location the user describes, not floating in the gas.
- **Growth.** A design fire usually grows as t²: HRR(t) = α·t² until the peak.
  Standard growth rates, with the time to reach 1055 kW:
  slow α = 0.00293 kW/s² (600 s), medium 0.0117 (300 s), fast 0.0469 (150 s),
  ultra-fast 0.1876 (75 s). Time to peak = √(peak / α). Express it as a ramp on
  the fire surface's HRR: fraction (t / t_peak)² up to t_peak, then 1.
  With no growth rate given, a steady fire (ramp-free) is the honest default.
- **Fuel and soot.** The reaction fuel sets the heat of combustion and the
  smoke. Typical soot yields (kg soot / kg fuel): wood 0.015, PMMA 0.022,
  propane 0.024, heptane 0.037, flexible polyurethane foam 0.10–0.23,
  polystyrene 0.16. Visibility results scale with the soot yield, so pick it
  for the burning material, not by default.
- Prefer a **prescribed HRR** (a burner) over pyrolysis models for design
  fires: it is what the engineer specified and it does not depend on material
  properties the user never gave.
