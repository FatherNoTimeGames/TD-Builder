# TD Builder

## Status and index

**Milestone** · Find the core loop  
**Phase** · Concept exploration, January 1, 2027

- [Learning Godot](learning-godot.md) collects the video queue, chapter links and ten independent practice lessons.
- [Mazing first](#mazing-first) covers construction, replacement and paused undo.
- [Targeting in crowds](#targeting-in-crowds) covers hit rules, targeting priorities and manual aim.
- [Final assault](#final-assault) covers spire charging, proposed horde milestones and victory.
- [First victory](#first-victory) records the narrative direction and the reveal (spoilers).
- [Run pacing](#run-pacing) covers continuous attacks and assault pacing.
- [Darkness and difficulty](#darkness-and-difficulty) covers enemy count and health scaling.
- [Spire and expansion](#spire-and-expansion) covers the objective and construction economy.
- [Isometric scale](#isometric-scale) covers the current art experiment.
- [Landmarks and breaches](#landmarks-and-breaches) covers integrated sites and blocked enemies.
- [Progression](#progression) covers permanent tower stats and landmark rewards.
- [Discovery](#discovery) covers landmark visibility and open enemy arrival rules.
- [Paper test](#paper-test) compares discovery timing later.

**Confirmed process** · Discuss one major decision at a time. Keep the workload feasible for one developer creating the art. Implementation requires an explicit go-ahead.

**Known risk** · Untested. If the shortest connection always pays off, the player may build narrow paths to rewards without thinking about defense.

## Mazing first

**Confirmed priority** · Establish classic maze building and automatic tower fire before balancing sealed routes or adding support enemies. Keep the enemy predictable so the player can see how layout affects the outcome.

**Proposed paper test** · Can a player make one tower more effective by changing the route with the same wall budget? Use one entrance, one spire, one basic tower and identical walkers. Hold enemy health and count fixed for the comparison. Compare a long detour outside tower range with a shorter bend that brings enemies through range twice. Advance if the player can predict which layout earns more shots and improve a layout after watching it.

**Confirmed placement** · Walls and towers both obstruct movement and use the same placement grid. A tower can go directly on a valid empty tile or replace a wall on that tile with the wall's full gold cost credited toward the purchase. The tower becomes the sole structure on that tile. No wall remains underneath. This lets players invest in a maze early and add firepower without dismantling it. Prices remain open.

**Provisional movement** · Treat each occupied tile as blocked to preserve routes during replacements. Use four-directional paths with smooth turns inside walkable space. Allow some overlap subject to the [crowd tests](#targeting-in-crowds). Crowd density remains open.

**Provisional** · Preview the new route before placement. For this test only, reject placements that leave any active enemy or entrance without a path to the spire. Revisit [breaches](#landmarks-and-breaches) after the open-route test.

**Confirmed construction during combat** · Construction is instantaneous. An enemy blocks placement on its own tile only. Affected enemies immediately recalculate their routes, even if they must turn around. Selling returns a fraction of the original cost. The loss makes repeated rerouting expensive while keeping emergency changes available. The wall-to-tower credit is the exception described under confirmed placement.

**Balance check** · Alternate between two open corridors. Compare gold earned during each detour with the cost of selling and rebuilding the blocking wall. Use the initial resale rate below and revisit it after playtesting.

**Confirmed for playtesting** · Sell clears the tile and returns 75% of the structure's price. Replace swaps structures without opening the route. A tower can be replaced by a wall or another tower. Credit its normal resale value toward the new price and return any excess as gold. Display the net change before the swap. The full wall credit described above still applies when replacing a wall with a tower.

**Confirmed paused undo** · Until play resumes, undo construction performed during the current pause for its full value. Restore the previous structure and gold balance when undoing a replacement. Earlier purchases remain subject to normal sale rules.

**Open** · When do paused edits affect [darkness and difficulty](#darkness-and-difficulty) and [landmark rewards](#progression)? Proposed approach is to preview the new layout, route and coverage boundary while paused, then reveal hidden terrain and apply progression once to the final layout on resume. This prevents free scouting, collecting an unlock through a temporary connection or raising enemy health with a discarded plan.

## Targeting in crowds

**Confirmed requirement** · A single-target shot can damage only its chosen enemy, even when several enemies share a position. Piercing must remain reliable in crowds.

**Proposed** · Judge piercing along the shot's straight path on the ground. Count distinct enemies in travel order, with a stable tie-break for coincident enemies. Each enemy takes damage at most once from that bolt. Check the whole distance travelled between updates so fast bolts cannot skip targets. Use a total hit limit per bolt to bound the benefit of dense stacks.

**Future checks** · Stack five enemies at one point. A single-target shot should damage only the selected one. A three-hit bolt should hit three distinct enemies once each, even across multiple updates. Repeat at a bend with an enemy outside the line and at accelerated game speed. No implementation or tests yet.

**Confirmed targeting** · Towers have configurable target priorities. Exclude automatic searches for the highest hit count or densest cluster. Piercing and area-of-effect towers also support manual aim, leaving the choice of firing line or impact point to the player.

**Confirmed for the first test** · Manual aim is a standing order. A piercing tower watches its assigned line and an area tower watches its assigned impact zone. When ready, the tower fires automatically if a valid enemy is inside. Otherwise it holds fire, even if another target is in range. This preserves the shot for the chosen approach. The order lasts until the player changes or clears it.

**Proposed** · Default to First (least route distance remaining to the spire). Display the firing line or blast circle during aiming.

**Future check** · Send a lone enemy outside the marked zone followed by a group inside it. Verify the tower saves its shot for the group and retains the order after firing.

## Final assault

**Confirmed goal** · Several distinct defenses should be able to win. Avoid mandatory tower combinations, specific landmark rolls or a single required counter.

**Provisional arc** · Early runs feel like endless survival. As players improve their layouts and [tower stats](#progression), they survive long enough to see the spire awaken and discover a final assault. Later attempts let them overcome it. Keep this as a pacing goal. No forced losses or minimum upgrade level have been agreed.

**Working direction** · The spire charges over time and awakens at full charge, triggering the final assault. Reclaiming territory accelerates charging. A compact fortress can reach the finale through survival alone. Expansion trades [higher enemy health](#darkness-and-difficulty) for less time under escalating pressure, but also leaves fewer opportunities to earn gold before the assault.

**Presentation direction** · Keep charge percentages and a progress bar off the HUD, including on repeat runs. Reconsider only if players cannot read the spire after testing visual cues.

**Provisional milestones** · At 50% and 75% charge, repeat a brief awakening scene with increasing intensity. Each triggers a distinct horde that serves as a miniboss. At full charge the same sequence culminates in the final assault. These thresholds are design values. The repeated pattern lets players anticipate danger while discovering the ending.

**Suggested test** · Reuse one in-engine sequence. Leave a visible change on the spire after each event. Ask whether a returning player recognizes the second warning and can distinguish it from the first without a meter.

**Next decision** · Should milestone hordes replace nearby [regular assaults](#run-pacing) or overlap them? Try replacing the nearest surge and allowing only one major horde at a time so rapid expansion cannot stack events. Check whether the second horde feels distinct using only enemy numbers, health and arrival spacing.

**Open** · If darkness returns, should the bonus track currently held land or the largest area held so far? Try preserving earned charge and adjusting only the rate to current territory. Compare the incentive to defend extensions against the risk of a slower recovery while enemy health stays high. Charge rates and run length remain open.

**Proposed** · At awakening, stop ordinary spawns and send a finite last host down existing routes. Win by clearing it with the spire intact. This preserves the value of the maze and prevents indefinitely rerouting enemies from winning by itself. Test whether different layouts can win and whether players can identify a change worth making after defeat.

The [first victory](#first-victory) reveals what defending the spire has accomplished.

## First victory

**Confirmed direction** · The fortress embraces high fantasy with a whimsical streak. Unicorns and colorful dragons are examples of the tower aesthetic. The player spends the run defending something beautiful. The ending should strongly imply that the player was the invader, leaving the player to reconsider who was defending the world.

**First win sequence**

1. Pull back from the fortress until the entire planet is visible. Reveal other spires across its surface.
2. Pull back farther to reveal several nearby planets bearing spires of their own.
3. The planet where the player just won explodes.

**Narrative intent** · Let the change in scale carry the reveal. The enemies’ determination to reach the spire and the escalating [assaults](#final-assault) can take on a second meaning without changing the combat rules.

**Open** · Who sent the spires, why the planet explodes, what the defenders know, the fate of the other worlds and what later victories show. The explosion’s visual style and any earlier clues remain undecided.

## Run pacing

**Confirmed for exploration** · Ordinary enemies keep arriving between increasingly intense assaults. Quieter stretches give the player room to expand while kills still bring in gold. The player can build during combat and pause freely to plan and place structures.

**Deferred** · A full day and night cycle. The current construction and gold systems give the player little reason to need a separate phase for economic or building tasks. Revisit only if the play experience warrants it.

## Darkness and difficulty

**Confirmed for exploration** · Darkness can reclaim territory when the fortress loses coverage. Pushing back more darkness makes enemies harder. That increase persists for the rest of the run even if the fog returns. The player must weigh the benefits of reaching a landmark against the lasting danger of expansion.

**Confirmed starting rule** · Elapsed time increases enemy numbers during [continuous attacks and assaults](#run-pacing). Expansion increases enemy health. Keep other enemy stats and behavior stable initially so each source of difficulty is easy to read.

**Deferred possibilities** · Enemies that boost nearby allies' health or speed, or heal them. Evaluate only after the maze works with ordinary enemies.

**Open** · How should expansion count? The proposed measure is the largest area the fortress has kept clear at one time. Count overlapping coverage once and exclude the faint visibility around distant landmarks. This allows repairs without repeatedly raising difficulty. The alternative counts every distinct tile ever cleared, so moving into new territory after a loss can increase danger even before the fortress regains its previous size.

**Open** · Tune both curves after testing routes. Check whether staying small to accumulate gold is too effective and whether losing both visibility and a landmark buff makes recovery too difficult.

## Spire and expansion

**Confirmed direction**

- Enemies seek a thin spire rising high into the sky at the top of the map. Its silhouette should keep the objective recognizable as the fortress grows.
- Begin building around the spire. Extend the fortress outward and use buildings to steer enemies. This gives each placement an immediate defensive purpose.
- Build out to landmarks that unlock abilities, strengthen existing effects or change how the whole build works. These destinations give players a reason to expand beyond a compact defense.
- Enemies drop gold. Both walls and towers cost gold, so extending toward a landmark competes with buying firepower. This revises the earlier resource-free direction. Supply lines and citizens remain excluded.

**Provisional** · Autonomous combat, limited vertical growth and compounding choices within a run.

**Open** · How does the player afford the first defense before earning gold? Damage values, repair rules and enemy entry points remain undecided.

## Isometric scale

**Confirmed direction** · Isometric dark fantasy pixel art with [whimsical high-fantasy towers](#first-victory). Explore a larger scale for more detail before committing to a full asset set.

**Provisional art study** · One 32×32 ground tile projects to a 64×32 diamond using the current convention. One 8×8 wall piece projects to a 16×8 diamond before adding vertical height. A default straight wall spans the center in one direction and can adapt to connecting neighbors. Pieces are visual subdivisions of one [placement](#mazing-first). Tower heights and final sprite sizes remain open.

**Centering check** · Four pieces span a straight tile. Center the strip across ground coordinates 12–20, leaving 12 on each side. An 8-unit grid anchored at the tile corner has no centered row. For a turn, try a centered 8×8 core with 12-unit arms to the relevant edge midpoints, or use a 16×16 post with one 8×8 piece on each connected side. These are art options only.

**Wall study** · The green block represents ground with a temporary color. The centered wall spans the tile. The mockup leaves foundation requirements and the terrain palette undecided.

**Suggested art check** · Use the same ground anchor for both tower heights. Place an enemy on the path immediately behind each tower and check visibility at gameplay zoom.

## Landmarks and breaches

**Confirmed starting direction** · A reached landmark becomes a visually distinct part of the fortress for that run. Keeping it on the map lets the player see where the fortress has expanded.

**Provisional** · The landmark's [build-wide buff](#progression) requires a continuous physical connection to the spire. Enemies follow an open path to the spire, even on a long detour. Only enemies with no route attack buildings. This lets players steer attackers and makes sealing a route a deliberate risk.

**Proposed** · If the last connection breaks, leave the landmark in place and suspend its buff. Restore the same buff automatically on reconnection. A permanent tower unlock survives disconnection.

**Deferred** · Which structure should blocked enemies attack? Compare the nearest obstruction, the route requiring the fewest structures to break and the fastest predicted breach including travel and durability. Check whether a player can predict the target before placing the final wall.

**Known risk** · If players always leave one winding route open, connections may rarely be threatened. Test whether the gold spent on long detours already balances their benefit before adding exceptions.

## Progression

**Confirmed direction** · Players can permanently improve stats across all towers between runs. The stats, costs and limits remain open. A landmark choice buffs the build as a whole for the current run. Its associated tower has a distinct function. They may share a theme, but the buff should work without purchasing that tower.

**Provisional** · Each landmark offers three buffs, each paired with a permanent tower unlock. In the preferred standard mode, every previously unlocked tower is available to purchase with gold from the start of each run. This gives players freedom to plan a layout around any tower they have earned.

**Open** · On a later run, should all three buffs remain freely selectable even when the player owns the associated tower? Keeping every choice available preserves the landmark's tactical value. Showing unlock status separately helps players distinguish the current benefit from the permanent reward.

**Open** · When does a newly unlocked tower first become purchasable? Could the desire to complete the collection outweigh choosing a useful buff?

**Deferred** · Optional modes could offer randomized tower drafts, either alone or alongside a limited starting loadout. No additional modes are committed for release.

## Discovery

**Provisional** · Enemies emerge from black fog. Around distant landmarks, the fog thins in a circle so players can pick a direction to expand without managing a scout. This replaces the bird or drone proposal for now.

**Proposed** · Show the landmark silhouette through the haze while keeping passing enemies hidden until they enter fortress vision. A visible landmark offers a destination without acting as a free lookout.

**Open** · Does the fog conceal enemies travelling from farther away, determine where they spawn, or contain specific entrances? Compare what happens when a narrow extension reaches a landmark. Moving the spawn boundary with every wall could shorten warning time or change the direction of an assault.

**Open** · Which structures clear fog, how quickly darkness returns after coverage is lost and when players learn the landmark's exact choices.

## Paper test

**Deferred until after the maze test** · Does discovery timing change how the player weighs a landmark against the enemy route?

Mark a spire, an approaching group and two sites on a grid. One short extension diverts the group away from existing weapons. A longer extension keeps enemies in range. Try the same board with full information and with staged reveals. Ask when the player chose a destination and why.

Advance if the player can explain a tradeoff between the route and the reward while there is still time to change direction. Reconsider reveal timing if the choice feels blind.

**Deferred** · Release scope, technical architecture and detailed progression rules.

Reference points for discussion include [Dark Fantasy Tower Defense](https://store.steampowered.com/app/4488180/) for routing, [Creeper World 3](https://store.steampowered.com/app/280220/) for changing pressure, [Vampire Survivors](https://store.steampowered.com/app/1794680/) for compounding choices and [Cataclismo](https://store.steampowered.com/app/1422440/) for modular fortification.

**Audit baseline** · Root commit 465094943095498f8353fb3568b85f724323d385. Review every 20 commits and at major milestones.
