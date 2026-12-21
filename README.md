# _hex

*A speculative composition and computational instrument derived from the I Ching.*

_hex is an open-ended audiovisual system in which continual consultation of the I Ching gives rise to evolving musical and visual forms. It brings together procedural composition, chance, digital sound synthesis, real-time performance and computational visualization.

Rather than using the oracle to determine a composition once and for all, _hex incorporates the act of consultation into the ongoing production of the work. The resulting configurations become material for further operations, interpretations and encounters. The instrument is intentionally incomplete: its possibilities are discovered through engagement rather than exhausted by a predetermined score.

## Conceptual framework

_hex explores the relationship between structure and indeterminacy, intention and expectation, control and contingency. Its procedures provide a provisional organization of musical material without fully prescribing what that material will become in performance.

The system is informed by the I Ching's distinction between stable and changing lines, and by the possibility of meaningful correspondences emerging between otherwise independently constituted processes. Recursive casting, sequencing and modulation create occasions for discovering relationships that are not entirely anticipated by the composer or performer.

Estrangement is both a compositional strategy and a performative condition. By unsettling familiar ways of organizing sound and image, the system invites the performer to reconsider their expectations and participate in the formation of meaning. This is a speculative artistic practice, not a claim to establish the validity of divination or acausal relationships.

## System architecture

```text
                  I Ching consultation
                           │
                 Yarrow-stalk simulation
                           │
            Hexagrams and evolving sequences
                           │
             Pure Data / compositional control
                ┌──────────┴──────────┐
                ▼                     ▼
        Musical instruments      OSC messages
        FM / granular synthesis        │
                │                     ▼
              Sound           openFrameworks
                                3D renderer
                                      │
                                    Image
```

Pure Data is the control environment for the developing audiovisual system. It determines casting, sequencing, temporal relationships, musical modulation and visual control data. The proposed openFrameworks application renders the visual state communicated by Pd via OSC rather than introducing its own autonomous compositional decisions.

The same hexagram structures can inform musical and visual processes, without requiring all of their parameters to be coupled or interpreted in the same way.

## Hexagrams and consultation

The I Ching organizes its 64 primary hexagrams as six lines, each either solid (yang) or broken (yin). Including the possibility of a changing line produces four states per line:

| I Ching value | State | Binary code |
|---:|---|:---:|
| 8 | Stable yin (broken) | `00` |
| 7 | Stable yang (solid) | `01` |
| 6 | Changing yin (broken → solid) | `10` |
| 9 | Changing yang (solid → broken) | `11` |

For the shared computational representation, six two-bit states are packed into a 12-bit integer (0–4095). The least significant pair of bits represents the bottom line; the most significant pair represents the top line. The polarity bit and change bit remain distinct from continuously evolving musical or visual transition parameters.

### Casting and sequencing

- **`[castYarrowMethod]`** — simulates the traditional yarrow-stalk consultation to produce a hexagram, including stable and transitional lines. The newer Pd instrument work incorporates a related `[castYarrow]` object.
- **`[hexSequence]`** — aggregates repeated castings into larger arrays of line material. These arrays become the basis for evolving sequences; changing lines can participate in both the transformation of material and the procedures by which it is traversed.
- **Recursive modulation** — sequences can be used to direct other sequences, timings and operations: sequencers sequencing sequencers. The act of casting can continue during performance rather than being confined to a preparatory compositional stage.

The hexagram is therefore not simply a static representation or a set of six binary switches. It is a provisional configuration containing the potential for its own transformation.

## Musical system

The musical instruments use the six lines of a hexagram as an organizing structure. Pitch, register, amplitude, timing and other parameters may be derived from independently cast or evolving hexagrams.

### Synthesis instruments

| Instrument | Design |
|---|---|
| `[hexFM]` | Six-oscillator frequency-modulation synthesis organized through hexagram-derived control structures. |
| `[hexGranul8]` | Hexagram-driven granular synthesis, developed around independently evolving line-based processes. |
| `hexGrain` | Recent Pure Data granular instrument prototype developing the line-based granular architecture further. |

The instruments are related through their compositional logic, not a requirement that they share identical mappings or synthesis methods.

### Harmonic organization

The recent granular instrument employs two complementary six-note whole-tone pitch collections, allocated by line position from the bottom of the hexagram upward:

| Line (bottom to top) | Yang / solid | Yin / broken |
|---:|---|---|
| 1 | C | C♯ |
| 2 | D | D♯ |
| 3 | E | F |
| 4 | F♯ | G |
| 5 | G♯ | A |
| 6 | A♯ | B |

Stable lines retain their assigned pitch; changing lines introduce continuous pitch trajectories rather than only discrete note changes. Mutation times and transition curvature can be treated as compositional parameters. Master transposition preserves the relative pitch relationships within the instrument.

### Granular architecture

The current hexGrain design comprises six dedicated granular streams, one for each line. Each stream has its own pitch and registral trajectory; all share a sample buffer and common controls for playback position, grain size, position jitter and stereo spread.

- Continuous, overlapping windowed grains, with selectable density of four or eight grains per line across the instrument.
- Per-line pitch, register and amplitude modulation.
- Independent hexagrams for harmonic organization, registral distribution and amplitude.
- Independent casting, mutation durations and transition curvature for these three evolving structures.
- Shared sample selection, grain parameters, master transposition and master volume.
- Event-level amplitude envelopes and an emphasis on continuous, smooth transitions.

The musical result is an evolving relationship among the six streams, not the random selection of individual grain pitches.

The granular prototype has been developed through version 0.4.0. Earlier density optimizations were tested in Pd; the most recent integration of the three independently cast hexagrams and amplitude controls still requires further testing. These prototypes are not yet imported into this repository.

## Visual system

The proposed visual renderer is a real-time openFrameworks application controlled by Pure Data via OSC. It gives the six-line structure a spatial and material presence, allowing the same logical hexagram to inhabit multiple visual forms.

### Two-box rotational geometry

Each line always consists of two rectangular prisms. In an orthographic frontal view, the line reads as yin or yang according to the orientation of the pair.

- **Yin:** the gap between the two boxes is visible.
- **Yang:** a 90-degree rotation around the local Y axis turns the gap into the viewing direction, producing a continuous frontal silhouette.
- **Changing line:** Pd controls the continuous rotation between the two orientations.

The stable or changing logical state is distinct from the displayed pose. Each line has independently controllable dimensions, gap, rotation and color, while whole hexagrams can be independently rotated, scaled and transformed.

### Spatial organization and dimensional transformation

The renderer is designed to allow:

- Configurable grids of hexagrams and individually addressable lines.
- Changes in spacing, scale, color and orientation.
- Continuous vertical towers in which the six-line boundaries can visually disappear.
- Reversible spatial collapse toward configurable vanishing points.
- Continuous dimensional modulation from point to plane to volume.
- Transitions between orthographic and perspective projection, independent of viewing angle.

These operations make the hexagram a mutable spatial object while retaining its underlying encoded identity.

### Three-column matrix mode

An alternative geometry treats the hexagram as a three-column, six-row matrix of 18 potential elements. The center element determines whether a line appears solid or broken in a frontal view.

The three columns behave like independently moving reels. Their positions may move continuously, but each column must come to rest aligned with the common row grid. Pd determines the targets, timing and movement; openFrameworks renders the result.

The relationship between the matrix representation and the primary two-box geometry remains an area for development.

See the [3D hexagram renderer design specification](docs/hex-renderer-design.md) for detailed encoding, geometry, controls, OSC requirements and unresolved implementation questions.

## Development direction

The musical and visual systems are conceived as related but independently modulatable realizations of _hex. Development priorities include:

1. Consolidate the yarrow casting and sequencing tools and establish a shared representation of hexagram states.
2. Continue refining the FM and granular instruments, including independent harmonic, registral and amplitude processes.
3. Prototype the openFrameworks renderer and validate its line geometry and transitions against Pd control.
4. Extend its spatial organization, dimensional transformations and alternate matrix representation.
5. Develop the Pd-side OSC controller and explore relationships between sound and image in performance.

There is no requirement that visual parameters directly represent musical parameters at all times. Their relationships can themselves become the subject of compositional experimentation.

## Repository and documentation

- [3D hexagram renderer — working design specification](docs/hex-renderer-design.md)
- [Pure Data repository](https://github.com/nanofortran/Pure_Data) — related reusable Pd tools and development.

This repository is currently a design reference and development backup for the larger _hex project. Source code and patches will be added as the project evolves. The renderer is not yet implemented, and the final integrated audiovisual system remains an ongoing work.

**Jason E. Geistweidt**
