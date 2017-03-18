**Warning**: Information on this page is outdated, please see [[current documentation|https://docs.buildbot.net/current/manual/concepts.html#workers]] for actual information.


A [[BuildSlave]] is the machine that execute a [[BuildStep]]. A [[BuildMaster]] queues jobs (either from a [[ChangeSource]] or a [[BuildbotTry]] request) and the appropriate [[is found. Each [[BuildSlave]] is assigned to one or more ["Builder"]s (and a ["Builder"|"Builder"]]] can have multiple slaves), if no [[BuildSlaves]] are available then further incoming requests are queued until a [[BuildSlave]] is available.

[[User manual|http://buildbot.net/repos/trunk/docs/buildbot.html#Creating-a-buildslave]]

[[API docs|http://buildbot.sourceforge.net/API-0.7.5/buildbot.slave.bot.[[BuildSlave]]-class.html]]
