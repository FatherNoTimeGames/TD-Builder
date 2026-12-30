# TD Builder

## Status and index

**Milestone** · Find the core loop  
**Phase** · Concept exploration, December 29, 2026

- [Spire and expansion](#spire-and-expansion) covers the latest direction.
- [Discovery](#discovery) is the next decision.
- [Paper test](#paper-test) proposes a way to compare options.

**Confirmed process** · Discuss one major decision at a time. Keep the workload feasible for one developer creating the art. Implementation requires an explicit go-ahead.

**Known risk** · Untested. If the shortest connection always pays off, the player may build narrow paths to rewards without thinking about defense.

## Spire and expansion

**Confirmed direction**

- Enemies seek a thin spire rising high into the sky at the top of the map. Its silhouette should keep the objective recognizable as the fortress grows.
- Begin building around the spire. Extend the fortress outward and use buildings to steer enemies. This gives each placement an immediate defensive purpose.
- Build out to landmarks that unlock abilities, strengthen existing effects or change how the whole build works. These destinations give players a reason to expand beyond a compact defense.
- Exclude resource management, supply lines and citizens. Keep attention on placement and its combat consequences.

**Provisional** · Autonomous combat, limited vertical growth and compounding choices within a run. The dark fantasy pixel art experiment uses 32×32 pieces on a 32×16 isometric footprint. Check readability before producing a full set.

**Open** · What limits building opportunities? What happens when the last route to the spire closes? Building damage and enemy entry points remain undecided.

## Discovery

**Open** · How much does the player know before committing to a direction?

- Reveal sites and effects immediately for advance planning.
- Unlock an automatic scout such as a bird or drone during expansion for surprise and adaptation.
- Show landmarks and broad themes early, then reveal exact effects before the player commits to a long extension.

## Paper test

**Proposed** · Does discovery timing change how the player weighs a landmark against the enemy route?

Mark a spire, an approaching group and two sites on a grid. One short extension diverts the group away from existing weapons. A longer extension keeps enemies in range. Try the same board with full information and with staged reveals. Ask when the player chose a destination and why.

Advance if the player can explain a tradeoff between the route and the reward while there is still time to change direction. Reconsider reveal timing if the choice feels blind.

**Deferred** · Release scope, technical architecture and detailed progression rules.

Reference points for discussion include [Dark Fantasy Tower Defense](https://store.steampowered.com/app/4488180/) for routing, [Creeper World 3](https://store.steampowered.com/app/280220/) for changing pressure, [Vampire Survivors](https://store.steampowered.com/app/1794680/) for compounding choices and [Cataclismo](https://store.steampowered.com/app/1422440/) for modular fortification.

**Audit baseline** · Root commit 465094943095498f8353fb3568b85f724323d385. Review every 20 commits and at major milestones.
