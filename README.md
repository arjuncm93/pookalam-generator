# Pookalam Generator

Draw one wedge. The program repeats it 8× around, mirrors it, and packs every
enclosed region with flower petals to grow a full Onam pookalam.

**[Open the app →](https://arjuncm93.github.io/pookalam-generator/)**

One self-contained HTML file. No build step, no dependencies, no network calls.

## How it works

1. **You draw one wedge.** The bottom half of the screen is a single fundamental
   wedge, blown up — flower centre at the left, rim at the right, mirror line
   across the middle. Draw on either side and the reflection appears on the other.
2. **Radial repeat.** Every stroke is re-emitted at 8 rotations, and each rotation
   also gets a mirrored twin — 16 paths per stroke. That is what closes petals into
   lens shapes instead of leaving pinwheels.
3. **The program finds the beds.** The repeated outlines are rasterised to a
   black-on-white mask, then a scanline flood fill labels every enclosed region.
   Regions are clustered so all 16 rotated copies of a petal share one flower,
   which is why the result reads as concentric bands rather than confetti.
4. **The program grows the flowers.** Each bed is filled by cellular (Worley)
   bloom placement: nearest jittered bloom centre in a concentric lattice, with
   per-bloom size, brightness and warm/cool variation, plus a finer floret layer
   inside each bloom. Beds are measured for radial-vs-arc elongation, so long thin
   beds get marigold *strands* and wide beds get packed *blooms*.
5. **Finishing.** Ragged bed edges (keyed on the folded angle, so every copy frays
   identically), petal seams at the joins, a courtyard floor with contact shadow
   and lamp glints, a ragged marigold fringe, and whole flower heads on the rim.

## Controls

| | |
|---|---|
| **Pen / Line / Ring** | Ring lays a clean concentric band — it is what gives real pookalam structure |
| **Undo / Clear** | |
| **Recolour** | Asks the program for another palette |
| **Save PNG** | Exports at up to 2200×2200 |

Keyboard: `1` `2` `3` tools, `u` undo, `c` clear, `r` recolour, `e` export.

Colour, symmetry, petal size, seams and surface are all chosen by the program.

## Notes

Colour assignment is anchored to a single canonical analysis at 1000px, so an
exported PNG matches the preview exactly. Without that, rasterising at 2200px can
split or merge a bed that 1000px did not, and since the palette is walked in bed
order, one extra bed would rotate every colour.

Rings are the key to a good pookalam — lay two or three, then draw petals that
cross them. Colours come from *enclosed* regions, so an open stroke that crosses
nothing stays a line.
