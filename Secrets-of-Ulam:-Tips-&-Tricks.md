# Use the Source

If you are using the Ubuntu `ulam` package available from [ppa:ackley/mfm](https://launchpad.net/~ackley/+archive/ubuntu/mfm), you can find lots of `ulam` source code under [[`/usr/lib/ulam/`|file:///usr/lib/ulam/]].  For example:
 * `/usr/lib/ulam/ULAM/share/ulam/stdlib/` has the ulam source of all the standard library functions, and
 * `/usr/lib/ulam/ULAM/share/demos/` has the sources for all the included demos.  Related to that,
 * `/usr/lib/ulam/MFM/res/elements/demos/` has the `.mfz` files for all those demos.

# Secrets of the Event Window
* The `EventWindow` quark consumes 0 bits, so you can make it a data member of your element (or other class) without bit-budgetary fears.  Instances of `EventWindow` are traditionally named `ew`, whether they are data members or local variables.
* The [[EventWindow Map|https://github.com/elenasa/ULAM/wiki/Ulam-Standard-Library#eventwindow]] is your best friend.
## Watching Your Step at the Edge of the Universe
* There is a subtle difference between two very similar code passages:
 1. `ew[i] is Empty`, and
 2. `ew.isEmpty(i)`.

They act the same in all cases _except_ the former yields `true`, while the latter yields `false`, when `ew[i]` corresponds to a non-existent 'off the edge of the universe' site.  The latter is equivalent to a passage like `(ew.isLive(i) && ew[i] is Empty)`.
* Similarly, there is a subtle difference between this:
 1. `Atom a = ew[i]; ew[i] = ew[0]; ew[0] = a;` and this:
 2. `ew.swap(i,0)`,

in that the latter refuses to perform the swap unless `isLive()` is true of both its arguments, while the former can merrily cause the contents of `ew[0]` to vanish entirely off the edge of the universe.

# Creating an ulam project
* To create a new ulam project to hack on, try a sequence like this:

 ```
 $ mkdir MyNewUlamDir 
 $ cd MyNewUlamDir
 $ ulam -i
 [Wrote /home/you/ETCETC/MyNewUlamDir/Makefile]
 [Created /home/you/ETCETC/MyNewUlamDir/code/]
 [Created /home/you/ETCETC/MyNewUlamDir/notes/]
 [Wrote /home/you/ETCETC/MyNewUlamDir/code/Makefile]
 [Wrote /home/you/ETCETC/MyNewUlamDir/code/MyElement.ulam]
 $ make
```

and then start editing in `code/MyElement.ulam` or create addition ulam files like `code/Foo.ulam`, or whatever you want.  If ulam has been installed from the PPA package archive, this should 'just work'; if you have cloned the ulam and mfm git repos you will probably need to modify the variables `ULAM_BIN_DIR` and `MFM_BIN_DIR` in `code/Makefile`.

In addition to saying just `make` to rebuild your project, other useful ulam project make targets include:
 * `make run` which rebuilds the project as needed and then runs the resulting `.mfz` file in a single step.
 * `make ishtar` which produces a tar file (in the parent directory) containing all source code and generated files along with the captured compilation outputs.  If you are having a compilation issue that you don't understand, using `make ishtar` is the best way to capture the information to help others diagnose it.
