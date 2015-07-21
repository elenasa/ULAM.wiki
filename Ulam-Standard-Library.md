###Elements and Quarks

The _ulam_ standard library is downloadable from the ULAM github repo. While the _ulam_ code
provides the specifics, here, we highlight some of their feature services that may be
useful as you create your own MFM palette. These elements and quarks fall into
the following general categories:

0. core
0. stdlib
0. demos


###core

#####DReg

Dynamic Regulator element:  A parameterized version of the empty space
regulation and Res production.

#####Res

Generic resource.

#####Wall

An element that doesn't want to move or be moved.

###stdlib

#####AtomUtils

Atom utilities, a quark that deals with atom type, emptiness, make a
new, read a field of, and copy with modification.

#####C2D

Coordinate-to-Direction quark.

#####ColorUtils

Color utility quark.

#####DebugUtils

Debug utility quark.

#####Empty

Empty element stub.

#####EventWindow

Event Window quark, a "custom" array of atoms that deals with
positional site number, coordinate and symmetries.

#####Fail

A quark that causes the simulation to fail when called.

#####MDist

A quark that has access to selected MFM simulator 'MDist'
methods. Often some higher-level interface (such as WindowServices)
might be preferable to this.

#####Once

A quark that returns true once; and may be reset.

#####Random

Pseudorandom number generation service.

#####SiteUtils

Site utility quark.

#####WindowServices

Window Services element, a simple scanning framework to help
automate common event window search and selection tasks.

#####XTimer

Stochastic timer quark, with extended features.


###demos

#####Animal

#####Box

#####Burn

#####DLA

#####Evaporator

#####FX

#####FY

#####Grass

#####Plant

#####SiteRiter

#####Termite

#####TouchReporter

#####Trigger
