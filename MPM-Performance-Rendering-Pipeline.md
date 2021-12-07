As implemented in the official MPM API as part of [meico](https://github.com/cemfi/meico), method [`meico.mpm.elements.Performance.perform()`](https://github.com/cemfi/meico/blob/fe38b9fb021646b3a1da2b86715c3c93ae08b099/src/meico/mpm/elements/Performance.java).

### Definitions

| Term | Items covered |
|------|---------------|
| **All global MSM maps** | `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `pedalMap` |
| **All local MSM maps** for each MSM `part` includes | `score`, `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `programChangeMap`, `pedalMap`|
| **Cleanup List** | all elements in local and global `imprecisionMap.timing`, `imprecisionMap.dynamics`, `imprecisionMap.toneduration`, `imprecisionMap.tuning`|

### Performance Rendering Pipeline

During performance rendering, transformations are applied to MSM maps in the following sequence.
| Sequence | MPM Feature               | Effect |
|----------|---------------------------|--------|
| 1        | Global Rubato             | all global MSM maps; modifies `@date` |
| 2        | Global Tempo              | all global MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map |
| 3        | Global Asynchrony         | global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 4        | Global Timing Imprecision | global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5        |                           | For each MSM `part` (if a local map is given, the corresponding global map is ignored for this `part`) |
| 5.1      | Dynamics                  | local `score`; adds `@velocity` to all `note` elements; this will also generate a `channelVolumeMap` for sub-note dynamics instructions `<volume date="" value=""/>` which is added to the MSM `part`'s `dated` environment |
| 5.2      | Metrical Accentuation     | local `score`; modifies `@velocity` of the `note` elements |
| 5.3      | Articulation (excluding milliseconds modifiers) | local `score`; adds or modifies `@date`, `@duration`, `@velocity`, `@detuneCents`, `@detuneHz` |
| 5.4      | Rubato                    | all local MSM maps modifies `@date` |
| 5.5      | Tempo                     | all local MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map |
| 5.6      | Asynchrony                | local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5.7      | Timing Imprecision        | local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5.8      | Tempo                     | local `channelVolumeMap` (from step 5.1); adds `@milliseconds.date` |
| 5.9      | Asynchrony                | local `channelVolumeMap` (from step 5.1); modifies `@milliseconds.date` |
| 5.10     | Asynchrony                | local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5.11     | Articulation (milliseconds modifiers only) | local `score`; modifies `@milliseconds.date`, `@milliseconds.date.end` |
| 5.12     | Timing Imprecision        | local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5.13     | Dynamics Imprecision      | local `score`; modifies `@velocity` |
| 5.14     | Tone Duration Imprecision | local `score`; modifies `@milliseconds.date.end` |
| 5.15     | Tuning Imprecision        | local `score`; modifies `@tuning.offset` |
| 6        | Cleanup                   | removes `@milliseconds.date` from all elements in the Cleanup List |

The output is an altered and enriched MSM instance that can be exported to expressive MIDI.