
# Debugging

* Compile MFM: `DEBUG=1 make -k `
* MFM Debugging in GDB: 
  * `b MFMLongJmpHere` puts a breakpoint in the 'fail' execution sequence, allowing you to regain control while the context of the failure is still accessible;
  * `show args` (gives arguments to 'r' command); 
  * `info br` (lists all your breakpoints and conditions); 
  * `set scheduler-locking on` (on to suspend threads, off to restore threads);
  * `p MFM::LOG::m_logLevel=n` (n=9 for most debug messages to the screen, n=0 NONE, n=3 MESSAGE level);
  * `r {2B3}` (checkerboard grid layout, 2 columns, 3 rows, square tile dimension 'B' defined by src/drivers/mfmc/include/TileSizes.inc); 
  * `r {{2H3}}` (staggered grid layout, 2 columns, 3 rows, rectangular tile dimension 'H' defined by src/drivers/mfmc/include/TileSizes.inc); (_MFMv5+_ required for staggered layout) 
  * `r {{2H3}} -ep /path_to_my_new_element/code/.gen/bin/libcue.so` (puts my new ulam element in the tool panel); 
* Tiles in a grid are assumed to be the same size. Each tile has an EventWindow (EW), CacheProcessors (CP) for all 8 directions, and CP locks for up to 4 directions.
* Checkerboard grid layouts use 3 locks max (at corners); Staggered grid layouts use 2 locks max. (_MFMv5+_ required for staggered layout) 

