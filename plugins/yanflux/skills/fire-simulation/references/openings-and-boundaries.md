# Openings and boundaries

- The **domain boundary is a solid, inert wall** unless a face is opened. A
  room modelled as the whole domain is therefore sealed: its pressure rises,
  and smoke behaves nothing like a real compartment with leakage or a door.
- A **door, window or vent to outside** is an OPEN vent on a domain-boundary
  face, or the whole face set open. A gap left in obstruction walls only
  connects to the rest of the domain, which is still sealed.
- **Outdoor scenarios** (a fire in open air, a façade, a car park open on the
  sides): open every side face and the top; keep the floor solid.
- **Compartment with a doorway:** either open the domain face the door sits in
  (cheap, but the door jet meets the boundary immediately), or extend the domain
  outside the door and open the outer faces (more cells, better outflow).
  State which you chose.
- **Mechanical ventilation** (supply or exhaust at a given flow) is a vent with
  a volume flow or velocity, not an OPEN vent. In FDS a negative VEL or
  VOLUME_FLOW blows into the domain and a positive one draws out of it; check
  the field's description (get_schema, or the tool's schema) before writing a
  sign.
- **Ambient conditions** (temperature, wind) belong to the scenario-level
  settings; only set them when the user gives them.
