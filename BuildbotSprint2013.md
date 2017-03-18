We will be sprinting for the duration of the [[development sprints at [[PyCon]] 2013|https://us.pycon.org/2013/community/sprints/]]. We will have opportunities for one and all:

*  quick coding jobs that will produce something useful without grokking all of Buildbot (so-called "simple" tickets),
*  more substantial projects working on the next generation of Buildbot ("nine"),
*  more substantial projects proposed for Google Summer of Code,
*  some non-code tasks if you want to practice working with Git and GitHub, or
*  work on a project of your devising with the help and support of the Buildbot developers.

# Resources
* See [[SprintGettingStarted]] for a nice (printable) getting-started guide.
* github project: http://github.com/buildbot/buildbot
* [[Forking a project on [[GitHub]]|http://github.com/guides/fork-a-project-and-submit-your-modifications]]
* [[RunningBuildbotWithVirtualEnv]] - how to run buildbot locally for testing purposes

# Tickets

Each ticket is listed with its current owner.  If there's no owner, you're free to work on the ticket.  Otherwise, read the comments on the ticket to determine whether it's being worked on, and check in with the ticket owner or one of the core developers.

## Simple Tickets
The word "simple" here just means that it's good for a newcomer to Buildbot, because the bug doesn't require understanding more than one part of the code - it doesn't necessarily mean "easy"!
[[TicketQuery(order=priority,status!=closed,keywords~=simple,format=table,col=summary|owner,rows=description)]]

## Nine

Work for nine isn't broken out into tickets.  Instead, see [[README.md|https://github.com/buildbot/buildbot/blob/nine/README.md]] in the nine branch.  Good sprint projects are indicated in that file with a "sprinter" icon.

## Sprint Tickets
These are bugs that will (hopefully!) not take you more than a day to finish
[[TicketQuery(order=priority,status!=closed,keywords~=sprint,format=table,col=summary|owner)]]

## Project Ideas
These tickets are too large to finish during the sprints, but if you'd like to get started now and keep going after PyCon, pick one:
[[TicketQuery(order=priority,status!=closed,type=project-idea,format=table,col=summary|owner)]]
