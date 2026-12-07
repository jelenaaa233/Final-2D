# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
table 13:

break-down: https://docs.google.com/document/d/1R4EA6nM4H4N9eVCOL5yd7b_DKLYYtCJnHjEnYstXoxs/edit?tab=t.0

One technical problem I encountered was that the cat could kick, but the items would not fly away. After checking the Console, I found that the _rigidbody reference in the Kickable class was missing. I fixed the Rigidbody2D reference and encountered another error in the Explode() method because I had not created the explosion effect yet. To solve this, I created an empty prefab called ExplosionPlaceholder and assigned it to all kickable items. After testing again, the items disappeared correctly, the checklist updated, and the Console showed no errors.

### Milestone 2

One technical problem I encountered was that the cat sometimes could not jump after landing. After checking the floor collider, I found that `_isGrounded` was not updating correctly. I added `OnCollisionStay2D()` to check ground contact and vertical velocity while preventing double jumping.


## Playtesting Reports
### Milestone 1
#### Report 1
Playtest: Xiangyi

I found the game quite challenging, which made it fun and engaging. However, there was no results screen at the end of the game. Adding one would help players understand how well they performed.

#### Report 2
Playtest: Lexie

I think the difficulty level is well balanced. However, the results screen still displays “##” instead of the actual scores, which might be a bug. I also got stuck a few times, possibly due to collider issues, similar to what I experienced in my own game. Overall, I think the game is well designed and fun to play.

### Milestone 2
#### Report 1
Playtest: Xinyue Zhang

I really enjoyed Xinyue Zhang's game, and everything worked smoothly. However, the 15-second time limit felt a little too short, as I struggled to reach and kick all the required checklist items even after several attempts. I would suggest increasing the time limit slightly.

#### Report 2
Playtest: Xiangyi

Compared to Milestone 1, the game has improved significantly and feels much more complete, with no missing information. However, I still found it a little too challenging because there were too many items on the checklist, and some platforms were difficult to jump onto. I would suggest reducing the number of required items or adjusting the platform layout to improve the gameplay experience.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
