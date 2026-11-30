# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
table 13:

break-down: https://docs.google.com/document/d/1R4EA6nM4H4N9eVCOL5yd7b_DKLYYtCJnHjEnYstXoxs/edit?tab=t.0

One technical problem I encountered was that the cat could kick, but the items would not fly away. After checking the Console, I found that the _rigidbody reference in the Kickable class was missing. I fixed the Rigidbody2D reference and encountered another error in the Explode() method because I had not created the explosion effect yet. To solve this, I created an empty prefab called ExplosionPlaceholder and assigned it to all kickable items. After testing again, the items disappeared correctly, the checklist updated, and the Console showed no errors.

Playtest: Xiangyi

I found the game quite challenging, which made it fun and engaging. However, there was no results screen at the end of the game. Adding one would help players understand how well they performed.

Playtest: Lexie

I think the difficulty level is well balanced. However, the results screen still displays “##” instead of the actual scores, which might be a bug. I also got stuck a few times, possibly due to collider issues, similar to what I experienced in my own game. Overall, I think the game is well designed and fun to play.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
TODO.

#### Report 2
TODO.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
