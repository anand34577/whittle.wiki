## Parts library

Open it with **P**, the toolbar's **Parts** button, or **Start from a part** on the start screen. Filter by category (Mechanical, Fasteners, Enclosures, Everyday) or search.

Each part inserts as **ordinary features** with its own parameters, prefixed with the part name and a number (`gear1_teeth`, `gear2_teeth`, …), so it stays fully editable. Inserting is a single undo step. If bodies already exist, the new part is placed to the right of them with an editable **Place** move step, and the view re-fits.

| Part | Category | Parameters (defaults) | Built from |
|---|---|---|---|
| Spur gear | Mechanical | teeth 24, module 2 mm, thickness 8 mm, bore 5 mm | Gear sketch + extrude |
| Hex nut | Fasteners | across_flats 5.5 mm, height 2.4 mm, hole 3.2 mm (M3) | Hexagon + circle + extrude |
| Washer | Fasteners | outer 10 mm, inner 5.3 mm, thickness 1 mm | Two circles + extrude |
| Hex standoff | Fasteners | across_flats 5 mm, length 10 mm, hole 2.5 mm | Hexagon + circle + extrude |
| L bracket | Mechanical | length 40, height 30, width 20, thickness 4, hole 4.5 mm (M4) | L profile extruded both sides + a hole cut in each leg |
| Mounting plate | Mechanical | width 60, depth 40, thickness 3, hole 3.4 (M3), inset 5 mm | Rounded rectangle with four corner holes |
| Open box | Enclosures | length 70, width 50, height 30, wall 2 mm | Box + shell (top open) |
| Box lid | Enclosures | length 70, width 50, wall 2, fit_gap 0.2 mm | Plate + lip that fits inside the open box |
| Round knob | Everyday | diameter 30 mm, height 16 mm, ridges 18, shaft 6.2 mm | Ridged (gear-shaped) profile + blind shaft hole |
| Name tag | Everyday | width 70, height 24, thickness 3 mm | Rounded plate with key-ring hole + raised bold text "Whittle" |
| Vase | Everyday | height 90, radius 24, wall 1.6 mm | Loft through four circles + shell (top open) |
| Pulley | Mechanical | radius 20, width 10, groove 3, bore 5 mm | V-groove profile revolved |

---

## Templates

Templates replace the current design with a complete, editable example:

| Template | What it shows |
|---|---|
| Mounting plate | Parameters (`width`, `depth`, `thickness`, `hole`, `inset`), rounded plate, four holes driven by formulas, a centre slot |
| Project box | A 3D-printable enclosure: box with rounded corners, shelled to 2 mm walls, driven by length, width, height and wall parameters |
| Control knob | A revolved profile with a shaft hole, built from a sketch |
