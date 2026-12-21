# _hex — 3D hexagram renderer

**Working design specification / backup**  
**Date:** 2026-12-21  
**Status:** Consolidation of the December 17 design discussion; implementation pending.

## 1. Project scope

Develop a real-time, three-dimensional I Ching hexagram renderer in openFrameworks, controlled by Pure Data (Pd) via OSC. The renderer is an extension of the _hex project, not a separate divination or sequencing engine.

Pd retains responsibility for casting, sequencing, mutation, compositional decisions, timing, and control of the visual parameters. openFrameworks receives these decisions and renders the geometry. The visual application should not independently decide which hexagrams to cast, when lines change, or how a musical sequence evolves.

The conceptual aim is to move continuously between the recognizable I Ching icon and a spatial, mutable object: point, line, plane, and volume; individual hexagrams, grouped fields, continuous towers, and independently moving component columns.

## 2. Encoded hexagram

A hexagram has six lines, ordered from bottom to top. Use an unsigned 12-bit packed representation, transmitted as an OSC int32 (valid values 0–4095). Each line consumes two bits.

| Bits (change, polarity) | Decimal code | I Ching value | State |
|---|---:|---:|---|
| `00` | 0 | 8 | Stable yin (broken) |
| `01` | 1 | 7 | Stable yang (solid) |
| `10` | 2 | 6 | Changing yin (broken → solid) |
| `11` | 3 | 9 | Changing yang (solid → broken) |

The least significant two bits encode the bottom line; bits 10–11 encode the top line. Line indices are zero-based, with 0 at the bottom and 5 at the top. For packed integer `h` and line index `i`:

```cpp
unsigned code = (h >> (2 * i)) & 3u;
unsigned polarity = code & 1u;       // 0 yin, 1 yang
unsigned changing = (code >> 1) & 1u;
unsigned resultant = polarity ^ changing;
```

Examples:

- `0`: six stable yin lines.
- `1365` (`0x555`): six stable yang lines.
- `2730` (`0xAAA`): six changing yin lines.
- `4095` (`0xFFF`): six changing yang lines.

The two-bit state and transition progress must remain separate. Geometry at a transitional pose does not overwrite the logical line state. Pd decides when a mutation is committed and whether a new packed value is sent.

## 3. Primary geometry: a line made of two boxes

Every line of the hexagram is always constructed from **two rectangular prisms**, regardless of its polarity. A standard hexagram therefore contains twelve boxes.

In the resting yin configuration, the two boxes are separated horizontally along their local X axis, with an adjustable central gap. Each box extends the full depth along local Z. The assembled pair has a nominally square XZ footprint in its reference proportions.

With an orthographic frontal view looking along local Z:

- **Yin:** at local Y rotation 0°, the gap is visible and the line appears broken.
- **Yang:** rotate the same pair through 90° around local Y. The gap is now oriented along the viewing direction and the silhouette reads as a solid line.
- **Changing line:** interpolate between those orientations, retaining the same two physical boxes.

The square footprint makes the reference yin and yang silhouettes comparable in width. Independently altering the dimensions, gap, viewing angle or projection may reveal the construction and depart from the canonical icon. This is a deliberate expressive affordance.

The polarity rotation belongs to the pair as a whole, about the center of the line, rather than being a separate spin of the two boxes. The six lines remain individually transformable.

Use opaque box walls. Retain a black line at the connecting face/edge as discussed, so the underlying construction can remain legible where appropriate. The precise edge-drawing implementation, stroke width, occlusion behavior and visual treatment of changing-line indicators remain to be refined.

## 4. Per-line controls

Each of the six lines of each hexagram must expose independently addressable parameters to Pd.

| Parameter | Intended behavior |
|---|---|
| Encoded state | One of the four logical states in section 2 |
| Transition progress | Continuous position between original and resultant polarity |
| X dimension | Width of the line/boxes along local X |
| Y dimension | Line thickness/height |
| Z dimension | Depth |
| Gap | Separation of the two boxes along local X |
| Rotation X, Y, Z | Independent expressive rotation about the line center, in addition to its polarity rotation |
| Hue / saturation | Independent line color modulation |

Represent transition progress in the normalized interval 0–1. A proposed reference mapping, using degrees, is:

```text
stable yin:    0
stable yang:   90
changing yin:  90 × progress
changing yang: 90 × (1 − progress)
```

This mapping illustrates the intended orientation, not an autonomous transition scheduler. Pd determines the progress, trajectory and duration; openFrameworks renders the requested position. Independent expressive Y rotation must not change the logical yin/yang state.

The exact definition of box versus total-line dimensions, color brightness/alpha controls, transform rotation order and permissible parameter ranges still need to be finalized.

## 5. Whole-hexagram transformations

Each hexagram has its own identity, local origin and six-line geometry. Its controls should include:

- Independent X, Y and Z rotation of the whole hexagram.
- Scale, maintaining the relative arrangement of the six lines.
- Color control at the hexagram level in addition to per-line color.
- Inversion and palindrome/reversal operations for exploring relations among the lines.
- Per-hexagram collapse and expansion along a trajectory toward a configurable vanishing point.

These transformations operate in addition to individual line parameters. The logical six-line sequence must be distinguishable from its displayed orientation. The exact meanings and indexing of inversion versus palindrome, color inheritance and the transform composition order are still to be settled in the Pd control interface.

## 6. Grid and spatial organization

The renderer must support an adjustable rectangular grid of hexagrams.

- Set the number of hexagrams across and down independently.
- Address hexagrams by zero-based, row-major IDs.
- Center the grid around its reference origin.
- Control horizontal and vertical separation independently.
- Support overall grid scaling as well as per-hexagram scaling.
- Keep the vertical spacing between the six constituent lines distinct from the spacing between hexagrams.

For a grid of width `cols`, a useful mapping is `id = row * cols + column`. The grid resize policy (retaining identities and parameters), coordinate units and origin conventions need implementation-level agreement.

As vertical grid separation closes, multiple six-line hexagrams should be able to read as a continuous tower with no visually obvious six-line boundary. The discrete groupings and identities remain available to Pd even when the viewer sees one extended column of lines.

## 7. Vanishing point / spatial collapse

Hexagrams can collapse toward a selected point, then reverse the process and re-emerge.

Distinguish two independent aspects:

1. **Scale:** the object itself becomes smaller, possibly approaching a point.
2. **Spatial convergence:** the object's position moves toward a configurable target.

Pd should be able to modulate the amount of each independently, per hexagram or across the grid. A suggested continuous reference is position interpolation between the normal grid position and the vanishing target; the precise easing, target coordinate space, scale mapping and OSC addresses remain open. The operation should be reversible without losing the original grid position or line states.

## 8. Dimensional modulation and projection

The same object should move between planar and volumetric states rather than switching abruptly between unrelated 2D and 3D representations.

- Continuously compress or expand depth after the polarity rotation, preserving the intended frontal line silhouette at the flattened endpoint.
- Allow a point–plane–volume continuum through depth and scale controls.
- Support orthographic and perspective views, with a Pd-controlled continuous transition or equivalent continuously variable projection.
- Control viewing angle independently of the projection blend.
- Keep line and whole-hexagram rotations independently available during flattening and projection changes.

A nominally planar hexagram may open into depth or collapse again, depending on the independent parameters. Depth flattening must be distinguished from changing the line's two-bit polarity, spatial collapse and changing the camera. The precise flattening coordinate frame, projection interpolation and near/far clipping policy require prototyping; zero-depth geometry should remain visually meaningful.

## 9. Alternate mode: three-column / six-row matrix

A second representation treats a hexagram as a **3 × 6 matrix of 18 potential components**, arranged as three vertical columns of six elements. The middle element of each row represents the gap/center section.

In a frontal view, the two outer occupied elements establish the sides of a line. Occupancy of the center element determines whether the line is visually solid (yang) or broken (yin). Unlike the primary two-box rotational mode, the center itself is an independently addressable component of the matrix.

The three columns are analogous to the three reels of a slot machine:

- Each column can scroll independently along the vertical axis.
- Treat the six displayed rows as a window into the column's sequence of elements.
- Column offsets can be fractional during motion, expressed in units of line spacing.
- **Whenever motion stops, the column must be aligned with the common line grid.** Resting offsets are integers.
- The columns can move with different timing and trajectories, but all must arrive at grid-aligned resting positions.
- Pd determines the desired destination and timing; openFrameworks displays the requested offsets.

This allows temporarily dislocated, evolving hexagrams that resolve to recognizable aligned forms without imposing a fixed sequencing procedure on Pd.

The relationship between this 18-component representation and the primary two-box geometry, transitions between modes, sequence wrapping, off-window visibility, color and transform inheritance, and treatment of changing lines in matrix mode are open implementation questions.

## 10. OSC interface and responsibilities

The initial discussion established a Pd-led architecture, with a packed integer hexagram message and independently addressable geometry and layout controls. The final OSC vocabulary will be designed with the Pd interface.

Known interface concepts:

| Address / control | Data / meaning |
|---|---|
| `/hexagram` | int32 packed 12-bit hexagram; initial single-hexagram message |
| `/hexagram/0/column/{0,1,2}/offset` | Example from the reel discussion: continuous offset for one of three columns, with integer resting positions |

Indexed forms for assigning individual hexagrams in the grid and exact addresses for per-line and global parameters remain to be formalized. The following is a **control inventory**, not a finalized OSC API:

- Grid configuration: across, down, horizontal/vertical separation, scale.
- Hexagram: identity, encoded value, rotation, scale, color, inversion/reversal, collapse target and amount.
- Line: index, transition progress, XYZ dimensions, gap, XYZ rotation, hue and saturation.
- Scene/camera: projection blend, viewing angle, dimensional flattening, vanishing target.
- Matrix mode: column offsets, element occupancy/sequence data, mode selection.

Avoid hard-wiring musical decisions or I Ching casting into the rendering application. Pd will provide the controller patch; openFrameworks should supply a predictable visual response to the control data. OSC port, transport assumptions, update/bundle conventions, defaults, validation, frame interpolation and diagnostic/status messages remain to be specified.

## 11. Suggested implementation and verification sequence

This sequence is a proposed engineering plan, not an additional set of agreed design constraints.

1. Build one hexagram with the two-box geometry and verify the frontal orthographic yin/yang silhouettes.
2. Decode all four line states and verify bit order using known test values.
3. Add Pd-controlled transition progress and independent per-line dimensions, gap, rotations and color.
4. Add whole-hexagram transforms, the grid, row-major addressing and continuous towers.
5. Implement reversible collapse, independent scaling/convergence, depth flattening and projection controls.
6. Prototype the matrix/reel mode and confirm independent motion with aligned resting rows.
7. Finalize the OSC address vocabulary and Pd controller interface together.

Acceptance checks should include all four line states, correct bottom/top indexing, independent line and whole-hexagram control, stable grid positioning, reversible collapse, recognizable planar silhouettes, and visually aligned stopped matrix columns.

## 12. Open decisions

- Exact OSC messages and argument types for every parameter, including addressed multi-hexagram updates.
- Units, defaults, bounds, coordinate conventions, transform order and mode-specific parameter behavior.
- Black connecting-face/edge rendering and the appearance of changing lines beyond rotation.
- Logical/display semantics of inversion and palindrome/reversal.
- Projection interpolation and flattening behavior, especially at zero depth.
- Matrix element representation, reel data model, wrapping and mapping between the two geometry modes.
- Source layout, openFrameworks version, OSC receiver configuration and Pd controller implementation.

The specification documents the design as it stood in the December discussion. It is intended as a recoverable backup and starting point for development, not a claim that an implementation already exists.
