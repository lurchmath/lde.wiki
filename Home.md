**This project is undergoing a revision, starting in this documentation, which is still in progress.**

## Abstract

The Lurch Deductive Engine (LDE) will be the computational system at the heart of *Lurch.*  It processes whatever mathematical meaning the user has communicated to the application.  We call that application the client or the user interface (UI).  The primary client will be the browser-based application *Lurch,* in which the LDE will run in one or more background threads.  This wiki specifies how the LDE will function, with some necessary comments about the surrounding client.

## Status

The current state of affairs is as follows:

 * A very old desktop app is available [here](http://lurchmath.org/).  It works fine but doesn't do nearly as much as we eventually want it to be able to do.  It does not follow the UI/LDE separation paradigm described here; it was written before this new design.
 * A new web version is planned.  This repository will implement its internals, and is still being developed.  Its UI is mostly complete, and can be found [here](https://github.com/lurchmath/lurch).
 * The [existing documentation](https://lurchmath.github.io/lde/site/index.html) for this repository precedes an important redesign and will soon be superceded by this wiki.  Much of the old code will be re-used, but not all.
 * This wiki will become the new and definitive documentation, but that documentation-writing process has only recently begun, so this wiki is far from complete.