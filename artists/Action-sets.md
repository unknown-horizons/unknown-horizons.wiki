An **Action Set** is a group of actions and animations, used by e.g. a building or unit.
A unit can have multiple Action Sets, allowing the same class of unit to have multiple graphical looks.
It also allows to use the same sets of animations for different units, that share the same graphics.

**Please Note:**
It is very important that the structure is kept fully standard compliant and clean of other files than the ones intended.
Otherwise the loader will not work.

## Directory Structure

The directory structure is as follows:

`/as_<name><number>/<actionname>/<rotation>/<framenumber>.png`

  * `as_<name><number>/` is used as the identifier for this action set.
  * `<actionname>/` is used as the identifier for the action.

E.g.: `as_lumberjack0/work/45/0.png` would be a valid path:

  * action set name: `as_lumberjack0`
  * action name: `work`

It results from the following tree:

 * as_lumberjack0/
   * work/
     * 45/
       * 0.png
       * 1.png
       * 2.png
     * 135/
       * 0.png
       * 1.png
       * 2.png
     * 225/
       * 0.png
       * 1.png
       * 2.png
     * 315/
       * 0.png
       * 1.png
       * 2.png

   * move/
     * `tm_2000` (see *Changing the animation time* below)
     * 45/
       * 0.png
       * 1.png
       * 2.png
     * 135/
       * 0.png
       * 1.png
       * 2.png
     * 225/
       * 0.png
       * 1.png
       * 2.png
     * 315/
       * 0.png
       * 1.png
       * 2.png

## Changing the animation time

It is possible to change the time an action takes for its animations to complete.
Default time is **1000ms**.

To change the animation time, add a file `tm_<milliseconds>` to the directory as shown above.
A file `tm_60000` for example changes the action's time to 60 seconds.
The new time will be split up equally into all frames, e.g.:
4 frames (`{0,1,2,3}.png`) would result in each frame being set to a displayed time of 15 seconds.
