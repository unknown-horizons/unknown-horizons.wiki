This article covers the **organization application**.

For information on how to apply as a student, please visit [How to apply] (Steps-to-apply-2013)

## requirements

Google would like to know our answers to the following questions:


### Organization description

Our mission statement sounds as follows:

_**The Unknown Horizons project aims at creating a free and open source realtime economy simulation with strategy elements in an isometric 2D engine loosely oriented towards Sunflowers' Anno / A.D. series.**_

It is written in Python.

We apply together with our engine FIFE[1].

FIFE stands for Flexible Isometric Free Engine and is a cross platform game creation framework written in C++.
It provides you with the ability to create a game using Python interfaces.
FIFE also comes as a DLL or static library so you can use C++ as well.

The first commits to a repository of Unknown Horizons were made in October 2007, but the actual development started as a C++ project "OpenAnno" mid-2005 already.

Since then we have achieved a lot in terms of development and gameplay:

  * Building a core development group and attracting many patchers[2]
  * Releasing several highly playable releases of an open source real time strategy game
  * Using only high quality media under terms of a free, open license
  * Setting up an excellent infrastructure[3] that helps to focus on actual development
  * successfully introducing five students to open source development during Summer of Code 2011 and 2012
  
Students now have the opportunity to work with this infrastructure and a grown development team
while they will add and refine some very important features of Unknown Horizons.
This includes our multiplayer mode, Artificial Intelligence, the combat system,
and an idea about general gameplay improvements to be researched by students.

Because these topics are very interesting, we hope that we can retain students
after the Summer of Code and will put much effort into this.

FIFE on the other hand has several clients that base their games on it[4],
contributing improvements and feature requests alike.

Engine development thus helps many projects and not just one organization --
all three FIFE mentors know their code by heart and could come up with many own,
concrete suggestions what to work on.

Several of our proposed ideas allow students to assign priorities on their own where we
suggest some possible fields, but are very open to modifications on the student side.
We believe that practicing autonomous coding is more rewarding than working through a
bunch of open tickets and feature requests in our tracker.

Code refactoring and optimization also is an important field in programming, so we hope to
help students prepare for this while still having fun and motivation to continue contributing.
The FIFE ideas thus include refactoring, but never as the main task: We did notice last year
that ideas mainly about refactoring can cause students to lose motivation due to the lack of
exciting, visible results.

Instead, students will work together with engine clients and also implement new features
which were not possible before the code polishing.

Since we did not see a question relating to application templates for students this year,
we decided to just link it in this question instead: [5]

[1]: http://fifengine.net/

[2]: http://github.com/unknown-horizons/unknown-horizons/blob/master/doc/AUTHORS

[3]: https://github.com/unknown-horizons/unknown-horizons/wiki/admins

[4]: http://forums.fifengine.net/

[5]: https://github.com/unknown-horizons/unknown-horizons/wiki/Student-application-template-2013


### Organization home page url

`http://www.unknown-horizons.org/`


### Main organization license

* GPLv2


### Veteran/New

* Veteran


### Backup Admin

nihathrael


### If you chose "veteran" in the dropdown above, please summarize your involvement and the successes and challenges of your participation. Please also list your pass/fail rate for each year.

Yes, we did participate in 2011 and 2012, both years with
two students working on Unknown Horizons and one on FIFE.

All projects, except for one in 2012, were successful both considering
the actual work done and also the goal of gaining new long-term contributors.

Of the six students we mentored:
five successfully finished their project with us,
three are still participating on IRC or the forums,
two were actively delivering commits to our repository six months after their GSoC ended
and one is delivering commits to our repository while we are writing this application (two years after).
He also co-mentored in last year's GSoC and is planning on mentoring alone this year, if given the opportunity.

Looking at the code progress, we now have a working AI (written from scratch
in 2011, refined and improved in 2012) and a combat system in Unknown Horizons
as well as major performance improvements, a new gui library, support for
two other established ones and a new renderer in FIFE.

The tasks in Unknown Horizons were mostly concerned with setting up a base system
in 2011 which was thoroughly tested and shipped to our players in a release only
a few weeks after the final Summer of Code evaluations.
In 2012 these systems were extended and improved based on player feedback.
This time a release with all changes had to wait two more months because we
also wanted to include FIFE changes and their release took a bit longer.
We believe shipping changes reasonably fast is a great motivation for students
to stick around, so we will continue to push for this if accepted in 2013.

Our ideas in 2013 include plans to improve even further on the AI level,
as this is an ongoing place of construction and improvement: Whenever we
add more content and mechanics to the game, the AI should know how to react.
We would also like to focus on improving our content creation tools like
an editor for our maps and for scenarios, allowing non-developers to easily
supply content and contribute to our game without writing code.

Regarding our main intention of attracting new team members and retaining them
after the summer, we call the Summer of Code a huge success for the whole project.

Not only are many of our students still active and contribute, but also did we find
a lot of possible obstacles and challenges for everybody interested in joining our
projects especially in our first year.

We were able to improve our "Getting started" guides in a lot of ways
due to the feedback we received from students (not only those we could
accept in the end, but also several other applicants) and saw our
contributor amount almost double since last summer thanks to this.

On the scale of projects participating in the Summer of Code, we were
a rather small and new organization in 2011, so figuring out the best
approaches to mentoring was the major challenge we had to face during
the coding period.
In 2012 we were faced with the decision of failing one student for the
first time, which was not an easy task for the entire team.
In the end we had tried to reach out to the students with four different
mentors, on IRC, email and Skype; we discussed the situation and possible
consequences for more than a week before finally failing the student at midterms.

Looking back, we still think it was the correct decision, as we were not
receiving satisfying results even after rescheduling the project early on
due to issues the student had, and our mentors started to burn out.
It still felt awful to fail a student actually delivering work and
participating in our community early on, but probably was for the better.

On account of this, we thoroughly reviewed our communication guidelines
prior to this year's application. We decided that we have to be even
clearer about issues that we see and that we have to address them even
earlier, possibly in public. This means giving students more guidance
than in previous years, in the form of more control instead of a fairly
relaxed mentoring style.
We will stress the importance of our daily status mails and clearly tell
the student that we expect to receive them every day and that failing to
send them (with reasonable content) is going to be a reason to fail them.

For the remaining projects,
the whole team guided our students, so communication worked well and we
could focus on mentoring the students instead of mentoring their work only.

The students would send brief scrum-style mails several times a week with
a summary of their current challenges and plans, based on which we would
quickly notice something going off track, which fortunately didn't happen.

Attending the mentor summit was another huge success in both years for the
participants (of course), but also for everyone else on the team since we
got a lot of highly useful experience, knowledge and ideas which we applied
and plan to apply again, should we be accepted this year.
It always is a great place to meet people from other projects and set plans
for further projects that cover multiple gaming projects. As an example, we
were participating in a devroom on game development at FOSDEM 2012 and 2013.


### If you chose "new" in the dropdown above, have you applied in the past? If so, for what year(s)?

* n/a


### Why is your organization applying to participate in Google Summer of Code 2013? What do you hope to gain by participating?

We participated in GSoC 2011 and 2012 and were very pleased with the results,
which we hope to improve even further this year.

We were lucky enough to be accepted and to work with many bright, highly motivated
students who mostly exceeded the expectations we had by far.

Furthermore, our mentor summit attendees returned from the awesome summits
with a lot of ideas and suggestions as well as praise :-)

After discussing the ideas with the team and applying most of them,
such as polishing and pruning of the important homepage and wiki parts,
we saw the contributor amount to our project rise sharply.

The success of our students also dramatically increased the general development speed
(measured by the amount of fixed tickets, to about 400% of the previous level)
compared to our pre-GSoC level in 2011.

From there on, it was clear that with our knowledge gained both through our own
mentoring experience and those of all other mentors, we would love to again be
part in another Summer of Code and continue this success story.

We hope to attract a few fresh coders to realize ideas which have been tossed
around some time ago but were never tackled.

With interested students around, not only will we add more features, gameplay and
fun to Unknown Horizons, but also find what we ourselves need to further improve
in order to help new contributors and ease their start with us.

Unknown Horizons is already played by many people throughout all operating systems.
We hope to make open source gaming even more attractive by improving Unknown
Horizons and taking it to a new level by participating in the Google Summer of
Code -- just as our participations in 2011 and last year did.

Our interaction with the game engine project FIFE will also continue to improve since
we offer ideas for interested students to look into the machine room of our game, literally.
We believe that Unknown Horizons will benefit from these efforts as well as all other game clients of FIFE.

By proposing projects at the heart of the game engine we are able to supply
interested developers with very challenging tasks in game development.


### What is the URL for your Ideas page?

`https://github.com/unknown-horizons/unknown-horizons/wiki/Ideas-2013`


### What is the main development mailing list for your organization?

`http://lists.unknown-horizons.org/cgi-bin/mailman/listinfo/uh-user`


### What is the main IRC channel for your organization?

`#unknown-horizons on freenode`


### What criteria did you use to select your mentors for this year's program? Please be as specific as possible.

Mentors are found here: https://github.com/unknown-horizons/unknown-horizons/wiki/Mentors-2013

From last years' experience, our mentors know they have to be ready to
spend enough time with students to ensure they can work in a purposeful
and effective way.
When we discussed applying for GSoC again, two of our mentors in previous
years and one of most successful students of 2011 stepped up. Additionally,
one of our GCI mentors agreed on co-mentoring a GSoC student this year.

The entire team is also an un-official co-mentor, as in the previous years.
After asking our core engine developers at FIFE about joining our application
as they did in 2011 and last year, they again volunteered to look after one
or two students.

As a short summary for both parts of our application:

The Unknown Horizons mentors that we currently list as *possible*
have worked on the game resp. the engine for years
(and one of them excelled at their GSoC 2011 project).
They added an overwhelming amount of features and fixed uncounted bugs.
All of them also work together on several tasks or designs frequently,
so they will continue to mutually exchange mentoring experience while the GSoC projects go on.

On the FIFE side, prock, vtchill and helios together are nothing short
of the core development team of the engine. Various client developers
and past GSoC participants of course also contribute features, but
these three always know what's going on.

They have excellent connections to all game communities that rely on FIFE,
so knowledge is shared amongst everybody rather than buried somewhere.
Together they will be the most apt mentor team we could imagine for a FIFE project.

In general, everybody involved in the project will serve as mentor to a
certain degree, just as the past two years. Since our team is not too big,
most developers know the basics of each field where students could ask
questions in. We highly encourage our students to ask these on IRC
([1] is a short overview that gives directions on whom to ask)
and expect our developers to hang around there[2], providing helpful answers.
Since we are very active on IRC anyways, this has worked very well in the past.

[1]: https://github.com/unknown-horizons/unknown-horizons/wiki/Who-is-who

[2]: https://github.com/unknown-horizons/unknown-horizons/wiki/Getting-started#-irc-channel


### What is your plan for dealing with disappearing students?

We want that our students feel accepted and identify themselves with our organization.
To achieve this, all GSoC work will be merged into our master branch on a regular basis
(at least once each two weeks).
This will additionally lead to students receiving more helpful feedback
because our developers review `master` more often than other branches --
and are known to word their comments in a friendly way.
Seeing that we use the code our students gave them a lot of motivation
to continue in the past, so we'd like to keep this.

So far, we had no serious trouble with disappearing GSoC students, but life still happens
and we will actively try to counteract signs of disappearance. Our action plan:

First of all, nobody disappears without a good reason,
especially if he or she put a lot of work and enthusiasm into applying for it.

We have weekly IRC meetings with the whole development team and tightly integrate our students into these.
Each of them gets a time slot where new features worked on during the week are presented and we collect feedback[1].

With this integration, we hope that we are able to notice if a student shows signs of having a serious problem.

If students do not attend two of our weekly meetings in succession,
the mentors are encouraged to use the emergency contact information
stored in the private application part for such situations[2].

Should students ever toy with the idea of aborting all work on their idea,
we will hold a private IRC meeting[3] as soon as possible where student,
mentor and organization admin try to find out what happened and how we can still continue.

[1]: https://github.com/unknown-horizons/unknown-horizons/wiki/Ideas-2013#what-we-expect-from-students-working-on-uh-ideas

[2]: https://github.com/unknown-horizons/unknown-horizons/wiki/Private-application-template-2013

[3]: There exists a secret, invite-only channel which is registered at freenode
     for this purpose by our organization admin to ensure privacy of this meeting.
     So far it was only used once in 2012.


### What is your plan for dealing with disappearing mentors?

Our mentors are chosen from amongst the core development team that has worked
on UH for years and always been within our reach.
We trust their estimations in whether they have enough time to mentor participants or not.

Should there happen something unforeseeable, the project administrator is able to
temporarily look after the mentee and put efforts into finding a replacement closely
matching the previous mentor's experience and field of work as soon as possible.
Our mentors volunteered to temporarily look after more than one student in case of
emergency. Additionally, our mentors organized at least one co-mentor on their own,
so we will pair all students with at least two mentors, possibly more for some projects.

To ensure this supervision quality, we attached great importance to only selecting ideas
that could be guided by at least two of our regular mentors.
This allows us to handle the temporary disappearance of a single mentor without substantial
losses, and in particular without damaging the student working on a project with us.

Our organization administrator himself is not directly mentoring a student.
If he gets [hit by a bus](http://en.wikipedia.org/wiki/Bus_factor),
we thus do not have to replace both a mentor and an admin.
Of course, we still have our backup admin available who knows the ropes as well
(both of us were org admins the last two years already).


### What steps will you take to encourage students to interact with your project's community before and during the program?
Each student needs to work on at least one open ticket/feature before we consider
their application. We also require them to join our IRC channel (which is the main
communication channel for our organization) to talk through ideas they have for GSoC.

By requiring these two things, we make sure the students get to know the central parts
of our community and development process: the IRC channel and our Github organization.
We have weekly meetings on IRC, for which during GSoC we require a weekly report
from each student. This ensures regular interaction with the entire community and
allows the student to gather frequent and early feedback on their work.

Besides requiring them to participate in our meetings, we also ask for them to be
available on IRC during their GSoC working time. We made the experience that this
greatly helps involving students with the community, and often being able to ask
a question on IRC prevents getting stuck for hours, if not days.

We also provide our students with the opportunity to post development blog entries
about their work on our official homepage. This allows them to gather feedback
from a larger audience than the IRC channel or the forums. Encouraging those posts,
we had students blog about news unrelated to their projects in the past as well.


### What will you do to encourage that your accepted students stick with the project after Google Summer of Code concludes?
We hope to include all students in our community by applying the steps outlined above.
That should serve as a great motivation to stick with the project.
Additionally we try to merge and release the student's changes as early as possible.
If something is usable during midterms, we will release it to the public at that point
(or even earlier if possible). This makes sure the students see how we use their work
in the "real product". Releasing their code also allows the student to collect feedback
from real users, making the entire project a lot more exciting. And finally, being part
of a release process as early as possible also grows the community bond - in the past
we had students helping out with important tasks coming up during release preparation.

These steps are not something new to us but already taken for years now and thus
we can say that it worked pretty well in the past.

### Are you a new organization who has a Googler or other organization to vouch for you? If so, please list their name(s) here.

n/a

### Are you an established or larger organization who would like to vouch for a new organization applying this year? If so, please list their name(s) here.

n/a



## additional information

### fife

<see above>

### git

Our project repository is found at http://github.com/unknown-horizons.
It includes our source code as well as source files for graphics and audio content.
Everybody can get the latest development version of UH running with a clone of the source code repo,
but if you are interested in raw blender files for instance, our gfx repository is public as well.

If you are not familiar with git, check out our section about [taking to it](Getting_started#Getting_Unknown_Horizons_from_the_git_repository).

We believe that all development should happen in the master branch as long as it does not heavily affect usability of the game.

The reason for this *as long as* is that we from time to time ship new releases or weekly packages based on the master branch.

So if students have a task like creating a new GUI, they most probably want to do the first steps in an own (remote) branch and collect opinions on their progress there ;-)

### Github issues

We have moved to Github Issues from Trac a while back. Github Issues integrates nicely with the rest of Github, allowing us to close and reference tickets from commit messages. We expect our students to collect their issues here as well, as it is the central place to collect tasks for Unknown Horizons.

All in all there are many useful features for project planning and management, so we will really make sure that students check out what we talk about here --
they are likely to also work with bugtrackers when working for other organizations or companies.

### wiki

The developer wiki serves as Design Document and provides several cheatsheets
together with e.g. documentation about the database and YAML scenario structure.
It is not meant to be an official source of information since some articles can be
outdated or under construction due to a specification with many discussions going on.

Because wiki platforms are well known and require little special skills to edit,
we chose to manage our SoC applicants with a page in our Github Wiki this year.

As a starting point and to ensure creation of developer accounts, students will
answer the public part of our question template there, introducing themselves and their project.
With this account they can also be granted commit privileges easily later on.

### forums

If you're not a developer or want to discuss aspects that are not strictly development
related, our [forums](http://forum.unknown-horizons.org/) are a good place to post.

Be however aware that not all developers regularly check the forums, the
turnaround between question and a useful answer may be unneceesarily long.

Visiting our IRC channel is a better idea, even if nobody seems to be online,
many developers read the (non-public) channel logs and come back to you if you idle a bit.

We also allow forum posts without registration in our guest area there to help
players who may not be comfortable with IRC but still want to find solutions.

For the Summer of Code, students can also work with the forums to get to know other participants, their mentors and the team.
Forums are especially helpful if there is a time zone difference which inevitably leads to certain phases of silence and reduces real-time communication.

## tags for our organization

`c++, game_engine, opengl, optimization, sdl,`
`ai, ai_development, artificial_intelligence,`
`game, games, game_development, python,`
`graphical_user_interfaces, user_interface_design`

## role of a mentoring organization

Each mentoring organization is expected to provide:

  * A pool of project ideas for students to choose from, publicly published by the mentoring organization as an [Ideas list](Ideas 2013):[[Ideas 2013]] 
  * An organization administrator to act as the project's main point of contact for Google: **ChrisOelmueller**
  * A person or group responsible for review and ranking of student applications, both those proposals which tie into the org's [Ideas list](Ideas 2013) and "blue-sky" proposals: organization administrator, all mentors, members of our dev team 
  * A person or group of people responsible for monitoring the progress of each accepted student and to mentor her/him as the project progresses: all [mentors](Mentors 2012) 
  * A person or group responsible for taking over for a student's assigned mentor in the event they are unable to continue mentoring, e.g. take a vacation, have a family emergency: organization administrator, all mentors, members of our dev team 
  * A written evaluation of each student participant, including how s/he worked with the group, whether s/he should be invited back should we do another Google Summer of Code, etc.: organization administrator, all mentors 

In addition to these responsibilities, a mentoring organization should actively encourage each student developer to participate in the project's community in whichever way makes the most sense for the project, be it development mailing lists, idling in the project's IRC channel, participating in the project's forum, etc. 

A truly successful mentoring organization will work diligently to ensure that as many of their students as possible remain active project participants long after the conclusion of the program.


### Does your organization have an application template you would like to see students use? If so, please provide it now.

https://github.com/unknown-horizons/unknown-horizons/wiki/Student-application-template-2013


### What steps will you take to encourage students to interact with your project's community before, during and after the program?

The team ensures that our IRC channel on freenode stays as friendly to guests as it is now.

We provide an IRC webchat applet on our homepage[1] and many developers have alerts configured that trigger if guest nicknames join -- there are however many players or users otherwise related to the project that also try to help everybody as much as they can.

Further on, our public mailing list uh-user is open to anybody who wishes to discuss questions concerning game or code design.

Most discussion happens on IRC though and is posted to the list and our wiki after something has been agreed on in consensus.

During the project, our students will introduce the changes they made to our community in the meeting each week, answering questions and collecting opinions. The meeting summaries are posted on our dev blog on the main homepage[2] which serves as additional motivation to interact with our player community.

These steps are not something new to us but already taken for years now and thus we can say that it worked pretty well in the past.

[1]: http://www.unknown-horizons.org/irc/

[2]: http://www.unknown-horizons.org/

