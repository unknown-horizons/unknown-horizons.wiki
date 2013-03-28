# Singleplayer Mode using the Client/Server Model

### Our Problem
Currently our singleplayer code internally communicates differently than it does when in a multiplayer game. This leads to two problems:
  * Multiplayer mode is quite untested during development and as a result, very unstable
  * Both parts have to be maintained

### Our Idea
Unknown Horizons Singleplayer Mode should internally also use the client/server side of things. Just like in a normal multiplayer game. This should allow the multiplayer mode to become a lot more mature and prepare the code for the addition of multiplayer AI later on. 

This requires a server to be run locally during a single player game and all commands have to be sent over it.

### What you need

  * (Very) Good Python skills (must)
  * Knowledge of networking (must), even better using libenet (bonus)
  * Estimated difficulty: **Medium**

### What we expect

You work together with the entire team, this entails:

  * Weekly reports of your progress at our weekly dev meeting on IRC
  * Availability on IRC when you are working on Unknown Horizons
  * Active participation in the discussions on IRC/Mailing List/Forums
  * Daily status reports to your mentor (by mail)

You can shift around release goals and target dates in the planning stage as you like.
Once your mentor and you agreed on a rough timetable, only light modifications should
occur if there happens nothing unforeseeable.

  * No milestones from our side. Propose some to your mentors!

### What you can add

In general: If your mentor agrees, you can change almost everything in our descriptions.
They are just meant to provide guidance if you are not sure where to start or which way to choose.

### Who looks after you

Your mentors for this task will probably be one of:

  * nihathrael
  * gscai
