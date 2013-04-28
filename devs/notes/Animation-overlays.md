Basic idea
----------
Add small graphics to buildings depending on their inventory. Imagine lumberjack having a pile of boards around.

FIFE supports this now: [fifengine/fifengine#201](https://github.com/fifengine/fifengine/issues/201)

How to test
-----------
* FIFE branch `overlays`
* UH branch `overlays`
* Check [`world.building.building`] (https://github.com/unknown-horizons/unknown-horizons/commit/03e51a9e73a29cc8203a1c46469f7cd5bc7d02ea) and [the images] (https://github.com/unknown-horizons/unknown-horizons/commit/2724a7a8141be5bcac5bcf76807367f68055317e)

Design
------
TBD

Additional
---------
* Fields show their status using `idle_full` actions instead (last animation step), so they do not need overlays
* Other buildings do not store physical resources, or uninteresting ones.
  Do not show overlays for those.
  What about the farm with the huge amount of possible resources there?
* Unit producers (which can store large amounts of multiple resources) could combine some of the levels to reduce visual clutter.
  E.g. boat builder (12 tons of four resources) shows `nothing`/`medium`/`rather full`
* Storage buildings could display generic boxes, barrels, etc. to indicate collector utilization

Test buildings
-------------
Buildings to test this feature with (by priority, most useful first)

Building             | Resource
---------------------|----------------
lumberjack           | boards
brickyard            | bricks
tobacconist          | tobaccos
butchery             | meat