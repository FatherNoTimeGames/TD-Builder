# TD Builder

## Status and index

**Milestone** · Find the core loop  
**Phase** · Concept exploration, December 29, 2026

- [Design brief](#design-brief)
- [First decision](#first-decision)
- [Paper test](#paper-test)

**Confirmed** · Discuss one major decision at a time. Keep the workload feasible for one developer creating the art. Implementation requires an explicit go-ahead. No mechanics or technical choices have been approved.

**Next task** · Discuss what should make a player want to extend the fortress. Record the agreed direction and its rationale here before moving on to pacing.

**Known issues** · No playtest evidence yet. The main design risk is that compact builds always win, leaving outward growth purely decorative.

## Design brief

**Provisional** · Explore an interconnected fantasy fortress that fights autonomously. Its changing silhouette should show how the player's defenses have evolved. Consider mostly horizontal expansion, occasional height, and compounding choices within a run.

The current art experiment uses expressive dark fantasy pixel art with 32×32 pieces on a 32×16 isometric footprint. Treat these dimensions as a working sample. Check whether a rear weapon and a threatened wall remain legible together before producing a full set.

## First decision

**Open** · What should changing the outline accomplish?

- **Direct enemies.** Build a route that exposes attackers to fire for longer. Risk the fortress becoming a maze.
- **Shape the fighting front.** Project a bastion to fire along a wall or form a courtyard covered from both sides. The projection itself becomes vulnerable.
- **Claim ground.** Reach valuable sites before they are overrun. This gives expansion a clear purpose but can make the map dictate the build.
- **Combine selectively.** A contested site could tempt players away from an already effective defensive line. First check whether positioning alone creates an interesting choice.

Reference points for discussion include [Dark Fantasy Tower Defense](https://store.steampowered.com/app/4488180/) for routing, [Creeper World 3](https://store.steampowered.com/app/280220/) for changing pressure, [Vampire Survivors](https://store.steampowered.com/app/1794680/) for compounding choices and [Cataclismo](https://store.steampowered.com/app/1422440/) for modular fortification.

## Paper test

**Proposed, unapproved** · Does the same set of pieces invite different layouts when the threat changes?

Give the player a keep, two wall sections and two automatic bolt throwers. Bolts travel straight through a line of enemies. Mark the approaching enemies and preview the firing lines. Compare a broad assault with a dense column. Enemies attack the first structure they encounter. Let the player rearrange the same pieces between attacks.

Expand the idea if the player voluntarily changes the outline, predicts why that will help and can see the result in combat. If the same compact arrangement wins both times, revisit the interaction between firing lines and attackers before adding more pieces.

**Deferred** · Upgrade selection, construction timing, damage recovery, vertical building rules, release scope and technical architecture. Revisit after discussing the first decision.

**Audit** · Initial documentation only. No code, dependencies or prior commits. Use the root commit as the baseline for future audits.
