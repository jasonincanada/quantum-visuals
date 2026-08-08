# Project Journal

## August 5, 2026 — The Case of the Traveling Phase

    Note: This whole section is AI-written, based on our chat session that day. I left it unedited

The day began with a small question: what is the simplest SVG description of
an X gate?

Two blue paths crossing in a `24 x 24` view box seemed like an open-and-shut
case. It was not. The first clue was the green ring from the original visual.
The little X had nowhere to put it. We enlarged the basic gate cell to
`180 x 100`, kept the wire endpoints at `x=48` and `x=132`, and reserved the
space around the crossing for annotations and phases.

That led to the first useful rule of the project: every gate should own a
predictable local coordinate system. Once that rule was in place, gates could
be stacked with 100-unit translations and reused through SVG `<symbol>` and
`<use>` elements. We also clarified a subtle point about SVG coordinates: a
300-pixel-tall image has raster rows `0` through `299`, but its continuous SVG
space still has a boundary at `y=300`. That boundary is exactly where
neighboring gate cells should meet.

The next suspect was duplication. Blue, green, and yellow glow filters all had
different names but identical contents. They collapsed neatly into one generic
filter because `SourceGraphic` carries its own color into the blur. A little
later, however, the vertical Z wires looked thin and suspiciously dull. The
culprit turned out to be the filter region: percentages were being calculated
from each path's bounding box, and a nearly vertical path has almost no width.
The glow was being clipped at the scene. Switching to an explicit
`userSpaceOnUse` region restored the missing light.

The phase ring produced its own twist. Drawing the full ellipse over the wires
looked flat. Moving the whole ellipse behind them was better, but still not
quite right. The final construction split each ring into a rear arc and a front
arc, with the wires rendered between them. A wider black under-stroke then
removed the rear glow near each wire, leaving a clean margin. That was the
moment the ring stopped looking like a mark on the page and started looking
like a hoop surrounding the gate.

With the visual grammar taking shape, we assembled the essential evidence:

- Blue crossed wires for `X`
- Blue/red straight wires for `Z`
- Green/yellow crossed wires for `Y`
- Green, yellow, and red phase rings for `i`, `-i`, and `-1`
- Green, yellow, and red X gates for the corresponding integrated phases

There were corrections along the way. `-iX.svg` was briefly green before being
corrected to yellow. `ZY.svg` acquired a green phase ring and was renamed
`iZY.svg`. These were not wasted turns; each correction sharpened the contract
between color, phase, filename, and algebra.

Then came the larger case: showing two paths from `YXY` to `-1X`.

The first tableau had the right general silhouette but several details were
wrong. The stacked gates were read in the wrong symbolic order. Arrows appeared
where exact equals signs belonged. The branch endpoints collapsed their phase
factors into red too early. Piece by piece, the picture gave up the truth.

The governing convention is now explicit: visual sigils run top-to-bottom, but
the top gate is the right-most factor in the mathematical expression. That
changed labels such as `(iZ)Y` into `Y(iZ)` and `Y(-iZ)` into `(-iZ)Y`.

The upper branch now preserves two separate green `i` factors, while the lower
branch preserves two separate yellow `-i` factors. Both converge on a shared
blue X with one red `-1` ring, followed by the all-red `-1X`. Extra identity
stages were added so a newer reader can watch the phase migrate rather than
being asked to accept a sudden change of color.

Animation supplied the final testimony. One SVG untwisted the Y and X wires
while keeping their moving junctions connected. Another grew a green ring from
zero radius while shifting green to blue and yellow to red. The combined
version synchronized the untwist, recoloring, ring expansion, and contraction
of the lower identity wires. At the end, the two-gate stack pulls itself into a
single centered gate: one blue wire, one red wire, and the green phase hoop.

For the crew on Discord, the browser animation was sampled into a native-size
`180 x 200` GIF at 20 frames per second. The final loop runs for six seconds and
keeps the initial and final poses on screen long enough to read.

The README was rewritten at the end of the session, replacing its old TODO
scaffold with the visual grammar, mathematical convention, asset catalogue,
animation notes, and the useful back-and-forth that uncovered all of the above.

The case is not closed. The next lead is a friendly textual format that can
describe gates, phases, shared endpoints, and tableau rows without mentioning
raw pixels. But the hard part—the language of the picture—is no longer a
mystery.
