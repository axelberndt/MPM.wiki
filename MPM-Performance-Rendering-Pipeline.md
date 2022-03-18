As implemented in the official MPM API as part of [meico](https://github.com/cemfi/meico), method [`meico.mpm.elements.Performance.perform()`](https://github.com/cemfi/meico/blob/fe38b9fb021646b3a1da2b86715c3c93ae08b099/src/meico/mpm/elements/Performance.java).

### Definitions

| Term | Items covered |
|------|---------------|
| **All global MSM maps** | `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `pedalMap` |
| **All local MSM maps** for each MSM `part` includes | `score`, `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `programChangeMap`, `pedalMap`|

### Performance Rendering Pipeline

During performance rendering, transformations are applied to MSM maps in the following sequence.
| Sequence | MPM Feature               | Effect |
|----------|---------------------------|--------|
| 1        | Temporary Attributes      | the values of `@date`, `@date.end` and `@duration` are copied into newly added `@date.perf`, `@date.end.perf` and `@duration.perf`, so the original remains unaltered |
| 2        | Global Rubato             | all global MSM maps; modifies `@date.perf` |
| 3        | Global Tempo              | all global MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map |
| 4        | Global Asynchrony         | global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 5        | Global Timing Imprecision | global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 6        |                           | For each MSM `part` (if a local map is given, the corresponding global map is ignored for this `part`) |
| 6.1      | Temporary Attributes      | the values of `@date`, `@date.end` and `@duration` are copied into newly added `@date.perf`, `@date.end.perf` and `@duration.perf`, so the original remains unaltered |
| 6.2      | Dynamics                  | local `score`; adds `@velocity` to all `note` elements; this will also generate a `channelVolumeMap` for sub-note dynamics instructions `<volume date="", date.perf="" value=""/>` which is added to the MSM `part`'s `dated` environment |
| 6.3      | Metrical Accentuation     | local `score`; modifies `@velocity` of the `note` elements |
| 6.4      | Articulation (excluding milliseconds modifiers) | local `score`; adds or modifies `@date.perf`, `@duration.perf`, `@velocity`, `@detuneCents`, `@detuneHz` |
| 6.5      | Rubato                    | all local MSM maps modifies `@date.perf` |
| 6.6      | Tempo                     | all local MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map |
| 6.7      | Asynchrony                | local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 6.8      | Timing Imprecision        | local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 6.9      | Tempo                     | local `channelVolumeMap` (from step 5.1); adds `@milliseconds.date` |
| 6.10      | Asynchrony                | local `channelVolumeMap` (from step 5.1); modifies `@milliseconds.date` |
| 6.11     | Asynchrony                | local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 6.12     | Articulation (milliseconds modifiers only) | local `score`; modifies `@milliseconds.date`, `@milliseconds.date.end` |
| 6.13     | Timing Imprecision        | local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end` |
| 6.14     | Dynamics Imprecision      | local `score`; modifies `@velocity` |
| 6.15     | Tone Duration Imprecision | local `score`; modifies `@milliseconds.date.end` |
| 6.16     | Tuning Imprecision        | local `score`; modifies `@tuning.offset` |
| 7        | Cleanup                   | obsolete |

The output is an altered and enriched MSM instance that can be exported to expressive MIDI.