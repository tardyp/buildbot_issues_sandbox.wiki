# C-Based Workers
[[inline, depth=3)]|[TOC(CBuildslave,]]

This page describes details on a **C**-based worker using `C` and `C++`.
----
# Purpose

----
# Requirements
These are absolute requirements that must be in the final version, irrespective of the model chosen.

* Multi-platform, eg Windows, Unix.

----
# Comparison
Comparison between different models.
**Note**: This only covers the differences between models, not `C`/`C++`.

## Fork
 __Good__::
* A crash will only take down an individual build.
* Less complex to work with (stateless)
* Blocking interface keeps things realtime.

 __Bad__::
* Might require (slight) changes to how commands/builds are run.
* When the master dies the worker needs to idle out could consume resources.
* Potential to use more memory, however the daemon would be extremely small.

## Select
 __Good__::
* Single process
* Low memory footprint

 __Bad__::
* Must keep an internal state and track all protocol traffic for each respective build.
* Crashing will take down all builds, unless multiple workers are launched which defeats the purpose of using select.

## Thread
 __Good__::
* Fast
* Highly efficient usage of memory.

 __Bad__::
* Complex to write multi-platform
* Crashing will take down all builds, unless multiple workers are launched which defeats the purpose of using threads.
