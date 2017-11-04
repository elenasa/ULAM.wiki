* The [[EventWindow Map|https://github.com/elenasa/ULAM/wiki/Ulam-Standard-Library#eventwindow]] is your best friend.
* Tiles in a grid are assumed to be the same size.
* Each tile has an EventWindow (EW), CacheProcessors (CP) for all 8 directions, CP locks for up to 4 directions. 
* GDB: 
  * show args (gives arguments to 'r' command); 
  * info br (lists all your breakpoints and conditions); 
  * set scheduler-locking on (to suspend threads);
  * p MFM::LOG::m_logLevel=n (n=9 for most debug messages to the screen, n=0 NONE, n=3 MESSAGE level);
  * r {2B3} (checkerboard grid layout, 2 columns, 3 rows, square tile dimension 'B' defined by src/drivers/mfmc/include/TileSizes.inc); 
  * r {{2H3}} (staggered grid layout, 2 columns, 3 rows, rectangular tile dimension 'H' defined by src/drivers/mfmc/include/TileSizes.inc); 
  * r {{2H3}} -ep /path_to_my_new_element/code/.gen/bin/libcue.so (puts my ulam element in the tool panel); 


