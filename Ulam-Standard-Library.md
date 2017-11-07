### Elements and Quarks

The _ulam_ standard library is included in the ULAM distribution, and
can be found in `ulam1/share/ulam` (or, if you are using the Ubuntu
packages rather than the git repo, in `/usr/lib/ulam/ULAM/share/ulam`). 
While the _ulam_ code provides the specifics, here, we highlight some of 
their feature services that may be useful as you create your own MFM 
palette. These elements and quarks fall into the following general 
categories:

0. core
0. stdlib
0. demos


### core

##### DReg

DReg, short for 'Dynamic Regulator', performs stochastic 
empty space and resource management.  When we are a DReg, during 
an event we examine one randomly chosen adjacent site, and distinguish
two primary courses of action: 

 0. **Creation:** If the adjacent site is empty, we move into 
that site.  In addition, we _may_ leave our previous location 
empty, or fill it with another DReg, or fill it with an atom of 
'Res', a generic 'resource' element.

 0. **Destruction:** If the adjacent site is occupied by a DReg 
(case 1), or by anything else (case 2), we _may_ leave it alone, 
and do nothing, or we may erase it and then occupy that site, 
leaving our previous site empty.

This DReg element implementation provides four model parameters to modify 
our behavior:

 0. **DReg creation:** (`pDREG_CREATE`) The odds of making a DReg,
given the adjacent space is empty.  A value of 1 means we always make
a DReg in this situation, 10 means a 1-in-10 or 10% chance, etc.  The
default value is 1000, corresponding to a 0.1% chance of DReg creation
in that situation.

 0. **Res creation:** (`pRES_CREATE`) The odds of making a Res,
given the adjacent space is empty _and_ we decided not to make
another DReg.  A value of 1 means we always make
a Res in this situation, 10 means a 1-in-10 or 10% chance, etc.
The default value is 200, corresponding to a 0.5% chance of Res creation
in that situation.

 0. **Destroy DReg:** (`pDREG_DESTROY`) The odds of erasing an
adjacent site, given that it contains a DReg (case 1 above).  A value of 1 means 
we always erase the DReg in this situation, 10 means a 1-in-10 or 
10% chance, etc.  The default value is 10, corresponding to a 
10% chance of DReg destruction in that situation. (Note how large that is!)

 0. **General Destruction:** (`pANY_DESTROY`) The odds of erasing an
adjacent non-empty site, assuming the site either does not contain a DReg 
_or_ it does but we decided not to erase it (case 2 above).  A value of 1 means we always 
erase the site in this situation, 10 means a 1-in-10 or 10% chance, etc.
The default value is 100, corresponding to a 1% chance of destruction in that situation.


##### Res

Generic resource element.  When we are a Res, we diffuse into empty 
space, but have no other behavior. We are produced by DReg, primarily.  
One way that well-behaved elements can regulate their own growth is 
by creating more of themselves only when they can consume an equal number 
of Res during the same event.  Similarly, well-behaved elements, other than 
DReg, should generally not create Res unless they erase an equal or greater 
number of their own kind. 

##### Wall

Generic immobile element.  When we are a Wall, we want to be left alone
where we are.  To that end, we declare our `\diffusability` to be 0, to
inform well-behaved elements of our wish.  (See EventWindow.diffuse().)

### stdlib

##### AtomUtils

AtomUtils is a quark that provides utilities for dealing with atoms and 
their types.  An AtomUtils instance can access the numeric element type 
of any given atom as well as create a new instance of any element from 
its given numeric element type.  As a special case, it can test if an
atom is an Empty atom.  In addition, it can read an arbitrary field of
length 0 to 32 bits from anywhere in an atom, and produce a copy of an
atom containing a modified value for an arbitrary field of length 0 to
32 bits anywhere in the atom.

##### C2D

Coordinate in 2 Dimensions quark (see EventWindow).

##### ColorUtils

Color utility quark.

##### DebugUtils

Debug utility quark.

##### Empty

The Empty element.

##### EventWindow

Event Window quark provides access to the neighborhood.
The 1D and 2D site indices are mapped in the following diagram, where `0` or `(0,0)` is _self_. 
The C2D quark above provides the stdlib interface for 2D coordinates. 
Conversions between 1D and 2D indices are provided. 

[[images/event-window-10.png|width=400px]]

The layout of the EventWindow coordinate axes during events is North-Up East-Right, by default, per element. A structured comment parameter,`symmetries`, associated with an element can be used to select a different axis layout, or choose __randomly__ for each event among any or all of the 8 flips/rotations of the axes. More about this to come in Tips & Tricks.

##### Fail

A quark that causes the atom to be deleted when called.

##### MDist

A quark that has access to selected MFM simulator 'MDist'
methods. Often some higher-level interface (such as WindowServices)
might be preferable to this.

##### Once

A quark that returns true once; and may be reset. Cost is one bit.

##### Random

Pseudorandom number generation service.

##### SiteUtils

Site utility quark provides access to the base layer for painting the
site and temporary storage as well as sensing mouse movements and
clicks.

##### WindowServices

Window Services element is a simple scanning framework to help
automate common event window search and selection tasks.

##### XTimer

Stochastic timer quark with extended features.


### demos

##### Animal

Animal element has hunger, used as part of a simple ecological model
with Plant.

##### Box

A demo element that changes symmetry.

##### Burn

'Burnable' active media demo, consisting of Burn and Spark
elements. Trying various Burn shapes and arrangements, can you make a
fire that never goes out?

##### DLA

Diffusion Limited Aggregation demo element.

##### Evaporator

The anti-forkbomb element.

##### FX

FX, an element that swaps positions left and right.

##### FY

FY, an element that swaps positions up and down.

##### Grass

Grass element to grow something like Frobworld grass.

##### Plant

Plant element converts Res into Plants, DLA style. Consumed by Animals.

##### SiteRiter

SiteRiter element, a painting demo with SiteUtils. Two SiteRiter atoms
generated a random walk in 10 dimensions [[video|https://www.youtube.com/watch?v=mhNuB_U-VTs]].

##### Termite

Termite element to sort base atom types into piles.

##### TouchReporter

TouchReporter element demonstrates touch awareness features of SiteUtils.

##### Trigger

Trigger quark with safe, armed and pulled states. Used by Burn/Spark.
