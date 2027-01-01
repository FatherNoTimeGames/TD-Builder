# Learning Godot with TD Builder

[Project index](README.md) · [Open the temporary YouTube queue](https://www.youtube.com/watch_videos?video_ids=LOhfqjmasi0,e1zJS31tr88,okgT_FPic2w,MyZRsBUHmJo,iJnDhgHKvd8,CLcFC6ku240,GwCiGixlqiU,R_ZFRA1_ZGc,FXHVEYXN8Hk,1-f4WEy0GBg,RYKWMlxQCB0)

Use the individual links below to skip to a chapter or resume on another device. The queue opens whole videos. These are optional practice exercises in Godot 4 and GDScript. Game design decisions stay in the [project notes](README.md#status-and-index).

## Start here

1. [Brackeys · How to Make a Video Game](https://www.youtube.com/watch?v=LOhfqjmasi0) introduces scenes, nodes and the editor.
2. [Brackeys · How to Program in Godot](https://www.youtube.com/watch?v=e1zJS31tr88) covers GDScript. Return to [functions](https://www.youtube.com/watch?v=e1zJS31tr88&t=1108s), [arrays](https://www.youtube.com/watch?v=e1zJS31tr88&t=1473s) or [signals](https://www.youtube.com/watch?v=e1zJS31tr88&t=2434s) as needed.
3. Try [GDQuest’s interactive exercises](https://gdquest.github.io/learn-gdscript/) and keep the [Godot manual](https://docs.godotengine.org/en/stable/) handy.

Follow along in a practice project. Close the video, rebuild the part you need from memory and change one thing to see what happens.

## Construction

| Lesson | Watch | Try independently |
| --- | --- | --- |
| 1. Isometric tiles | [Wabsa Studios · Isometric TileSets](https://www.youtube.com/watch?v=okgT_FPic2w) | Display one of your wall sprites on a 64×32 diamond. |
| 2. Cursor | [Mostly Mad Productions · Grid snapping](https://www.youtube.com/watch?v=MyZRsBUHmJo) | Highlight the diamond under the cursor. Check all four edges. |
| 3. Construction | [Rungeon · Creating tiles during gameplay](https://www.youtube.com/watch?v=iJnDhgHKvd8) | Place and remove a wall without affecting its neighbors. |
| 4. Gold | [Brackeys · Variables and conditions, 8:38](https://www.youtube.com/watch?v=e1zJS31tr88&t=518s) | Try buying a wall with exactly enough gold and again with one gold less. |
| 5. Connections | [TileMapLayer terrains and autotiles](https://www.youtube.com/watch?v=CLcFC6ku240) | Make a straight wall turn a corner, then remove the corner piece. |

## Combat

Lessons 6 and 7 use [GDQuest’s Godot 4 survivor tutorial](https://www.youtube.com/watch?v=GwCiGixlqiU). Try adapting the moving player’s role to a stationary spire and the weapon’s role to a tower.

- [ ] **6. Enemy movement** · [Following a target, 46:10](https://www.youtube.com/watch?v=GwCiGixlqiU&t=2770s). Get one enemy to approach the spire on open ground.
- [ ] **7. Automatic fire** · [Detect and aim, 1:08:08](https://www.youtube.com/watch?v=GwCiGixlqiU&t=4088s) → [projectiles, 1:14:58](https://www.youtube.com/watch?v=GwCiGixlqiU&t=4498s) → [damage, 1:24:45](https://www.youtube.com/watch?v=GwCiGixlqiU&t=5085s) → [shooting, 1:28:05](https://www.youtube.com/watch?v=GwCiGixlqiU&t=5285s) → [enemy health, 1:36:47](https://www.youtube.com/watch?v=GwCiGixlqiU&t=5807s). Try two overlapping enemies and check which one takes damage. For another approach, see [nearest-enemy targeting and weapons](https://www.youtube.com/watch?v=R_ZFRA1_ZGc&t=60s).
- [ ] **8. Rewards** · [Enemy death and coin drops](https://www.youtube.com/watch?v=FXHVEYXN8Hk). Check that a defeated enemy awards gold exactly once.

## Routes and waves

- [ ] **9. Pathfinding** · [Queble · Three pathfinding methods](https://www.youtube.com/watch?v=1-f4WEy0GBg) or [jump to AStarGrid2D, 23:30](https://www.youtube.com/watch?v=1-f4WEy0GBg&t=1410s). Add a wall across an enemy’s route while leaving a detour open.
- [ ] **10. Waves** · [DevWorm · Enemy spawning](https://www.youtube.com/watch?v=RYKWMlxQCB0) and [wave transitions, 30:30](https://www.youtube.com/watch?v=RYKWMlxQCB0&t=1830s). Run one small group through the maze. Can you tell when the last enemy has been dealt with?
