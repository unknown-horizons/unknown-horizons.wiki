Basic idea
----------
Add small graphics to buildings depending on their inventory. Imagine lumberjack having a pile of boards around.

FIFE supports this now: [fifengine/fifengine#201](https://github.com/fifengine/fifengine/issues/201)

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