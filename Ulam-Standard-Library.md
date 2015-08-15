###Elements and Quarks

The _ulam_ standard library is included in the ULAM distribution, and
can be found in `ulam1/share/ulam`. While the _ulam_ code provides the
specifics, here, we highlight some of their feature services that may
be useful as you create your own MFM palette. These elements and
quarks fall into the following general categories:

0. core
0. stdlib
0. demos


###core

#####DReg

Dynamic Regulator element is a parameterized version of the empty space
regulation and Res production.

#####Res

Generic resource element that diffuses into empty space but has no
other behavior. Produced by DReg.

#####Wall

Wall is an element that doesn't want to move or be moved.

###stdlib

#####AtomUtils

Atom utilities is a quark that deals with atom type, emptiness, make a
new, read a field of, and copy with modification.

#####C2D

Coordinate in 2 Dimensions quark (see EventWindow).

#####ColorUtils

Color utility quark.

#####DebugUtils

Debug utility quark.

#####Empty

The Empty element.

#####EventWindow

Event Window quark provides access to the neighborhood.
The 1D and 2D site indices are mapped in the following diagram, where `0` or `(0,0)` is _self_. 
The C2D quark above provides the stdlib interface for 2D coordinates. 
Conversions between 1D and 2D indices are provided. 

![Event window indices](images/event-window-10.png)

[[images/event-window-10.png|width=300px]]

The layout of the EventWindow coordinate axes during events is North-Up East-Right, by default, per element. A structured comment parameter,`symmetries`, associated with an element can be used to select a different axis layout, or choose __randomly__ for each event among any or all of the 8 flips/rotations of the axes. More about this to come in Tips & Tricks.

#####Fail

A quark that causes the atom to be deleted when called.

#####MDist

A quark that has access to selected MFM simulator 'MDist'
methods. Often some higher-level interface (such as WindowServices)
might be preferable to this.

#####Once

A quark that returns true once; and may be reset. Cost is one bit.

#####Random

Pseudorandom number generation service.

#####SiteUtils

Site utility quark provides access to the base layer for painting the
site and temporary storage as well as sensing mouse movements and
clicks.

#####WindowServices

Window Services element is a simple scanning framework to help
automate common event window search and selection tasks.

#####XTimer

Stochastic timer quark with extended features.


###demos

#####Animal

Animal element has hunger, used as part of a simple ecological model
with Plant.

#####Box

A demo element that changes symmetry.

#####Burn

'Burnable' active media demo, consisting of Burn and Spark
elements. Trying various Burn shapes and arrangements, can you make a
fire that never goes out?

#####DLA

Diffusion Limited Aggregation demo element.

#####Evaporator

The anti-forkbomb element.

#####FX

FX, an element that swaps positions left and right.

#####FY

FY, an element that swaps positions up and down.

#####Grass

Grass element to grow something like Frobworld grass.

#####Plant

Plant element converts Res into Plants, DLA style. Consumed by Animals.

#####SiteRiter

SiteRiter element, a painting demo with SiteUtils. Two SiteRiter atoms
generated a random walk in 10 dimensions [[video|https://www.youtube.com/watch?v=mhNuB_U-VTs]].

#####Termite

Termite element to sort base atom types into piles.

#####TouchReporter

TouchReporter element demonstrates touch awareness features of SiteUtils.

#####Trigger

Trigger quark with safe, armed and pulled states. Used by Burn/Spark.
