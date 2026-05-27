# Roadmap
 
## Phase 1 — Core battle loop
> Battles & Battlers (00:02:11)
 
- [ ] `Battler` — holds the state of a Pokémon in battle
- [ ] `Move` — abstract supertype
- [ ] First concrete move
- [ ] `Battle` — orchestrates the turn loop
- [ ] Tests
---
 
## Phase 2 — Attempts
> Attempts Supertype · Attempts (00:13:02)
 
- [ ] `Attempt` supertype
- [ ] Concrete attempt types
- [ ] `Cascade` — chains attempts in sequence
- [ ] `Combo` — combines attempts with AND logic
- [ ] Tests
---
 
## Phase 3 — Conditions
> Preconditions & Applicability · Conditions (00:08:05)
 
- [ ] `Condition` interface
- [ ] `LogicalCondition` — AND / OR / NOT
- [ ] `ProbabilisticCondition` — accuracy-based failure
- [ ] `NumberCondition` — compares numeric values
- [ ] `BattlerCondition` — checks battler state
- [ ] `BattleCondition` — checks global battle state
- [ ] Wire conditions into `Move`
- [ ] Tests
---
 
## Phase 4 — Targets
> Targets · For-Combinator (00:28:56)
 
- [ ] `Target` abstraction
- [ ] Single target
- [ ] `ForCombinator` — applies an effect to multiple targets
- [ ] Tests
---
 
## Phase 5 — Effects
> Effects · Effect Sequences · Conditional Effects · Domain-Specific Effects (00:31:26)
 
- [ ] `Effect` interface
- [ ] Domain-specific effect subtypes
- [ ] `EffectSequence` — chains effects in order
- [ ] `ConditionalEffect` — secondary effect with a probability
- [ ] Wire effects into `Move`
- [ ] Tests
---
 
## Phase 6 — Numbers
> Numbers · Random Numbers · Combining Numbers · Pokémon Numbers (00:44:29)
 
- [ ] `Number` interface
- [ ] `FixedNumber`
- [ ] `RandomNumber`
- [ ] `CombinedNumber`
- [ ] Pokémon-specific number types derived from battler stats
- [ ] Replace all hardcoded numeric values
- [ ] Tests
---
 
## Phase 7 — Concrete moves
> Code Examples · Visualised Examples (00:50:51)
 
- [ ] Implement several real moves using all abstractions
- [ ] Each move should exercise a different combination of condition + effect + number
- [ ] Tests
---
 
## Phase 8 — Impossible states & documentation
> Making Impossible States Impossible (00:36:21)
 
- [ ] Review the model for states that should not be representable
- [ ] Export UML class diagram → `docs/`
- [ ] Javadoc on interfaces and supertypes
- [ ] Update `README.md` and wiki
---