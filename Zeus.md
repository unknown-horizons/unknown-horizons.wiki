The introduction of lots of new resources in tiers 4,5,6 is under construction in a branch.
Playing around with the new inhabitant demand situation a bit, I assessed this to be a rather pressing matter: There are too many resources, and the current happiness model (with all strings attached to it) cannot properly support the "full" game experience as planned.

UH's economy works fairly well and scales just fine if you consider the production of goods. It does however break down in two major areas when it comes to inhabitants interacting with goods. I'll outline the current system first, then explain some of the problems it currently has and show which of those are multiplied in severity for an increasing amount of resource types, before finally proposing a new model that tries to address some of those issues.

Current system
----
Bad

Current problems
----
Many

Proposal
----
All in all, the only feasible solution i see that would allow keeping most of what we have in place is moving the calculations "under the hood" to a differently scaled system, where resources are gradually used up in small fractions of one unit, think translating 1 food = 1000 micro-food.

Houses are able to store e.g. 1500 of those micro-units per resource. An inhabitant collecting food will fetch one food from main square or store (decrease settlement inventory by 1), but add 1000 micro-food to the house inventory upon arrival.
Every tick a fixed amount of fractional food is consumed, if available. That amount can be different between different resource types, depend on number of inhabitants and change with the house's tier as well.
When the house inventory falls below a certain limit, inhabitant collectors will try to refill that resource on the next collector run. Player-visible warnings can also be set up to trigger if the inventory amount falls below a certain limit, informing about what's most likely a supply shortage or infrastructural problem.

Happiness of one house can now be computed in a much more stable way than what's in place currently: Every tick, sum up the happiness gain for every resource with fulfilled demand, and magically use that sum to determine happiness. I'll get to the magic in a bit, first let's look at current production line specifications and how we could simplify them for the new system.

```yaml
       72:
         produces:
         - [RES.HAPPINESS, 5]
         changes_animation: false
         level: [TIER.SAILORS]
         enabled_by_default: false
         time: 90
         consumes:
         - [RES.FAITH, -1]
```

That is a lot of data, and as we can see it's only defining one of potentially six tiers.
Happiness gain for a resource will most likely need to be different in different tiers,
or at least game balance might appreciate an option for doing that if necessary.
So accounting for this, I propose defining a simple list of resources/amount/happiness
for every tier.
For Sailors (the most basic tier) and Aristocrats (the most advanced), the data format could look approximately like this:
```yaml
TIER.SAILORS:
  # happiness amount, resource consumed, resource amount consumed
  - [ 2, RES.HAPPINESS, RES.COMMUNITY,  1]
  - [26, RES.HAPPINESS, RES.FOOD,      15]
  - [10, RES.HAPPINESS, RES.FAITH,     10]
  # (consumed amount: before multipliers for number of inhabitant etc.)

TIER.PIONEERS:
# ...

TIER.ARISTOCRATS:
  - [ 2, RES.HAPPINESS, RES.COMMUNITY,      1]
  - [18, RES.HAPPINESS, RES.FOOD,          15]
  - [ 8, RES.HAPPINESS, RES.FAITH,         10]
  - [ 8, RES.HAPPINESS, RES.EDUCATION,     10]
  - [ 8, RES.HAPPINESS, RES.GET_TOGETHER,  10]
  - [ 8, RES.HAPPINESS, RES.TEXTILE,        5]
  - [ 8, RES.HAPPINESS, RES.TOBACCOS,      10]
  - [ 8, RES.HAPPINESS, RES.SPICES,        10]
  - [ 8, RES.HAPPINESS, RES.SALT,          10]
  - [ 8, RES.HAPPINESS, RES.HYGIENE,       10]
  - [ 8, RES.HAPPINESS, RES.CONFECTIONERY, 10]
  - [ 8, RES.HAPPINESS, RES.WINE_SOMETHIN, 10]
  - [ 8, RES.HAPPINESS, RES.FAITH_2,       10]
  - [ 8, RES.HAPPINESS, RES.EDUCATION_2,   10]
  - [ 8, RES.HAPPINESS, RES.SOCIETY,        5]
  - [ 8, RES.HAPPINESS, RES.LAMP_OIL,       5]
  - [ 8, RES.HAPPINESS, RES.JEWELLERY,      2]
  - [ 8, RES.HAPPINESS, RES.GARMENTS,       5]
  # etc...
```
As should become apparent given this list, mapping both those tiers to a reasonable happiness scale
between 0 and 100 requires some tinkering.
A first start is defining a *base happiness* for each tier.
For early tiers that value can be positive, but later on it would definitely need to be negative.
Base happiness of -60 or worse for aristocrats means you'd have to provide the resource equivalents of
90 happiness just to reach the current lower happiness limit of `30.0` for inhabitants to stop fleeing
their homes in disgust. You could say base happiness progression models rising inhabitant expectations :)

Still to address:
- taxes (influence on happiness, tax interval)
- notion of **requiring** certain resources (model by using numbers, what happens in higher tiers)
- service providers (huge issue in testing e.g. lighthouse, migrate back to old passive model or extend community hack?)
- number proportions for max storage/amount consumed/fetch cycle/player warning/being in want
- meta resource idea (how to translate to new system, introduce new resource types?)

Practical results
----
Playtesting a prototype of the suggested system, a working translation table should probably convert one unit of resources to 900 micro-units (as opposed to the 1000 mentioned above). This is because most current production lines use a base duration of 90 seconds, and all others use multiples of that (complete list of values in use right now: 60, 75, 90, 180). A mapping of 900:1 can easily retain all current properties and rescale to a 1-second workflow with only some minor rounding trouble, and will be used in the following. If we were to implement the proposed system, I'd suggest using a table of 1800:1 to get rid of the rounding issues as well (would want to keep the happiness integer between 0 and 100), but for conversion clarity and because I started with that in my preliminary prototype, I'll use 900 and some `.5` in this document. Sorry :-)

Example translation table (with those values and rounding):
```
*Current production line* => *Line converted to new system*
1 unit for 5 happiness every 90 seconds => 10 units for 5 happiness every second
1 unit for 5 happiness every 180 seconds => 5 units for 2.5 happiness every second
1 unit for 5 happiness every 60 seconds => 15 units for 7.5 happiness every second
```