_**The Unknown Horizons project aims at creating a free and open source realtime economy simulation with strategy elements in an isometric 2D engine loosely oriented towards Sunflowers' Anno / A.D. series.**_
It is written in Python.

We apply together with our engine FIFE.

_**FIFE is a free, open-source cross-platform game engine. It features hardware-accelerated 2D graphics, integrated GUI, audio support, lighting, map editor supporting top-down and isometric maps, pathfinding, virtual filesystem and more!**_
It is written in C++ and provides Python bindings.

## Our organization info page

Everything we told Google is found here: [[Application 2013]].

You can browse [this developer wiki](Home) for anything you'd like to know more about,
but you can as well ask on our [IRC](Getting-started#irc-activity) channel and we will happily give you a short introduction.

## Get to know the team

Our [IRC](Getting-started#irc-activity) channel is the place where everybody steps by very regularly
and where nearly all discussion and general chatter happens ;-)

Since there are many people in our channel (players and devs alike),
it's hard sometimes to find out who can help you with a question.

To ease working with our channel, we have thus created a **[short list of devs you can go to](Who is who)**.
That page also contains tips on how to handle questions in general, so make sure you check it out!

## What students could work on

Hint: The sidebar (on all pages detailing GSoC ideas) contains quick links to all other ones!

All of the following are short teasers describing an idea.
**Click on the blue headings for more details if you are interested.**

### UH ideas

##### **[[ Gameplay & Content |Ideas-2013:Extend-Gameplay-and-Content]]**  
We have a number of open areas where we would like to see the current
gameplay being extended.
We have some buildings in store where we are lacking the proper code to
simulate them and would like to extend some others. We also have a few
features in mind that lack man-power to implement, but that we would
absolutely love to see in-game.

Can you extend the range of gameplay with new features, ideas and
buildings in Unknown Horizons? Not the hardest task code-wise, but
game design can be even harder to get right!

##### **[[ Smarter AI         |Ideas-2013:Smarter-AI                 ]]**  
Our AI is not smart enough to appropriately respond to non-trivial
unexpected events.
The high level decision making part (what to build and higher levels)
should be improved such that the AI would be able to keep its empire
working well even if not many things are working out just the way it
hopes they do.

Teaching AI to be smart? Expect a **hard**, but very interesting task here!

##### **[[ Combat extension   |Ideas-2013:Combat-extension           ]]**  
The basic system for fighting (units & buildings, stances, cannons) is
implemented, but it still needs further development and extension to offer
interesting choices to players.

This idea can take many directions, you will have to decide the concrete
steps in accordance with the community and your mentor. Also, don't
forget to play Unknown Horizons on your own to find out what you think
our combat system is lacking most!

##### **[[ Scenario system    |Ideas-2013:Scenario-system            ]]**  
Currently Unknown Horizons only provides a very basic scenario system
without any editor integration and very few features.
This results in no significant contributions being made on the scenario
side of things, resulting in a lack of playable content.

Helping others contribute content is awesome, right?

##### **[[ SP Client/Server   |Ideas-2013:Singleplayer-ClientServer  ]]**  
Currently our singleplayer mode communicates events in a different way
than the multiplayer mode. This leads to two problems:
* Multiplayer mode is quite untested during development and thus very unstable.
* Both distinct parts have to be maintained.

Do you feel like simulating a singleplayer session as a multiplayer game
with a local server and a single human player? It won't be easy!


### FIFE ideas

##### **[[ Fifechan      |Ideas-2013:Fifechan-improvements ]]**  
FIFE recently forked the Guichan GUI library to fifechan because Guichan
is no longer under active development.
We require additional features in fifechan to support our clients needs
as well as our tools.

Pychan (the python implementation of fifechan) will also need to be updated
to reflect any changes in fifechan.
As a result we would like to see the fife map editor improved. You would, too!

##### **[[ Sound manager |Ideas-2013:Fife-soundmanager     ]]**  
Currently the FIFE sound manager is implemented mostly in python.
The FIFE library provides some basic interfaces to OpenAL to play sounds
but it lacks a lot of features you would expect.
This is why the python sound manager exists in the first place.
We would like the python sound manager to be replaced by a re-engineered
C++ version within FIFE itself allowing more features and flexibility.

#### Your own idea!

Of course those ideas are just proposals and you are encouraged to play around
with FIFE and UH to find something you would like to implement or improve.
Just talk to us on [IRC](Getting-started#irc-activity), perhaps prepare a small concept on your user page, and we will give feedback.

Once a particular project proposed by you is attracting the attention of a mentor from our team,
there's no reason to reject it because it was not listed on our ideas page.
We love to work with passionate developers who actively suggest topics to tackle!

### How to apply?
Read on!
More at the bottom of the page! _(Yes, you need to read **everything** in between.)_

## What students should know before starting work

  * All coding happens in our git repository.
    You thus need to be able to clone this repo and compile FIFE.
    Both are explained [on our homepage] (http://www.unknown-horizons.org/download/sources).
    If you are stuck or have any questions, please join our  [IRC](Getting-started#irc-activity) channel!
  * You can further outline your idea on your personal page in this wiki,
    including proposals for milestones and project scope. Make arrangements with your possible mentor!
  * We offer help on getting started with the project for each interested developer.
    Even if the following page is not only valid for GSoC students,
    we highly recommend the lecture: [[Getting started]].
  * To push your commits to github, you need an account there.
    Be sure to check the [[Git]] and [[Github]] cheatsheets
    as well as the [github help] (http://help.github.com/) -
    if you hesitate to work because you're not familiar enough with git,
    that is very bad and will slow down overall progress.
    Ask whenever something is unclear!

## What we expect from students working on UH ideas

This is a list of everything you should agree on when joining our team.
If you have any concerns, be sure to mention these in your application.
This especially includes the scheduling of our regular meetings.
We will then try to find a solution together with you.

  * You spend your time on our [IRC](Getting-started#irc-activity) channel within your means when working on Unknown Horizons.
    This eases communication, makes brainstorming possible and boosts our overall productivity.
    Cf. [[Getting started#irc activity]]
  * You attend each of our weekly meetings (**sunday, 17:00 UTC, #unknown-horizons**)
    and present your work to all members of the dev team and interested players there.
    They will review it and provide corrections or new ideas where necessary.
  * Commit early, commit often.
    This review can only happen if you regularly commit your work and break it down into a lot of sensible commits.
    How could your mentor look after your work if you hide it from everybody?
    Reviewing huge patches that combine several unrelated changes unnecessary and a time sink.
  * Talk to the community!
    Unknown Horizons is a game, so you can get a lot of useful feedback
    by asking our players whenever you work on something visible to them.
    Post updates to the forums, the blog, your favorite social media network,
    tell your friends and family, just anybody, and you will suddenly find
    a lot of possible improvements you never thought about before :)

## How to apply

Read everything above?
Still on board and ready to jump into action?
Then read on: **[Steps to apply] (Steps-to-apply-2013)**
