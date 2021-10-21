# MPM Performance Rendering Pipeline

As implemented in the official MPM API as part of [meico](https://github.com/cemfi/meico), method [`meico.mpm.elements.Performance.perform()`](https://github.com/cemfi/meico/blob/fe38b9fb021646b3a1da2b86715c3c93ae08b099/src/meico/mpm/elements/Performance.java).

## Definitions

**All global MSM maps:** `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `pedalMap`.

**All local MSM maps** for each MSM `part` includes: `score`, `keySignatureMap`, `timeSignatureMap`, `sectionMap`, `sequencingMap`, `markerMap`, `programChangeMap`, `pedalMap`.

**Cleanup List:** all elements in local and global `imprecisionMap.timing`, `imprecisionMap.dynamics`, `imprecisionMap.toneduration`, `imprecisionMap.tuning`.

## Performance Rendering Pipeline

MPM maps are applied to MSM maps in this sequence:
1. **Global Rubato** &rarr; all global MSM maps; modifies `@date`
2. **Global Tempo** &rarr; all global MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map
3. **Global Asynchrony** &rarr; global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end`
4. **Global Timing Imprecision** &rarr; global `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end`
5. For each MSM `part` (if a local map is given, the corresponding global map is ignored for this `part`)
    1. **Dynamics** &rarr; local `score`; adds `@velocity` to all `note` elements; this will also generate a `channelVolumeMap` for sub-note dynamics instructions `<volume date="" value=""/>` which is added to the MSM `part`'s `dated` environment
    2. **Metrical Accentuation** &rarr; local `score`; modifies `@velocity` of the `note` elements
    3. **Articulation** (excluding milliseconds modifiers) &rarr; local `score`; adds or modifies `@date`, `@duration`, `@velocity`, `@detuneCents`, `@detuneHz`
    4. **Rubato** &rarr; all local MSM maps modifies `@date`
    5. **Tempo** &rarr; all local MSM maps; adds `@milliseconds.date` and `@milliseconds.date.end` to each element in the map
    6. **Asynchrony** &rarr; local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end`
    7. **Timing Imprecision** &rarr; local `pedalMap`; modifies `@milliseconds.date` and `@milliseconds.date.end`
    8. **Tempo** &rarr; local `channelVolumeMap` (from step 5.1); adds `@milliseconds.date`
    9. **Asynchrony** &rarr; local `channelVolumeMap` (from step 5.1); modifies `@milliseconds.date`
    10. **Asynchrony** &rarr; local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end`
    11. **Articulation** (milliseconds modifiers only) &rarr; local `score`; modifies `@milliseconds.date`, `@milliseconds.date.end`
    12. **Timing Imprecision** &rarr; local `score`; modifies `@milliseconds.date` and `@milliseconds.date.end`
    13. **Dynamics Imprecision** &rarr; local `score`; modifies `@velocity`
    14. **Tone Duration Imprecision** &rarr; local `score`; modifies `@milliseconds.date.end`
    15. **Tuning Imprecision** &rarr; local `score`; modifies `@tuning.offset`
6. **Cleanup** removes `@milliseconds.date` from all elements in the Cleanup List.

The output is an enriched MSM instance that can be exported to expressive MIDI.