# What is this for?
In this Wiki we give a list overview of the musical performance features that MPM already implements as well as features that have been proposed or came up in discussions. We hope that this list grow further, inspire fruitful discussions and contributions to the MPM schema definition.

# Features that MPM does not yet implement
...

# Features than are already implemented in MPM
- Timing
    - macro timing, i.e. tempo incl. constant tempo, instantaeous tempo changes as well as continuous tempo transitions (accelerando/ritardando)
    - micro timing
        - rubato, in the sense of a metronomic tempo variation, a deceleration or acceleration, which is compensated within a defined timeframe, so that the end of the timeframe is again synchronous with the underlying meter
        - asynchrony
        - agogic accents, i.e. a temporal offset of a single note, as part of articulation
        - non-systematic/quasi-random timing fluctuations
- Dynamics
    - macro dynamics, usually represented by dynamics instructions including instantaeous dynamics changes as well as continuous dynamics transitions (crescendo/decrescendo)
    - micro dynamics
        - metrical accentuation
        - single note accentuations, as part of articulation
        - non-systematic/quasi-random dynamics fluctuations
- Articulation, defined as a list of modifiers that are applied to a particular note's duration, dynamics, timing, tuning
- Several randomization models for timing, dynamics, tone duration and tuning
