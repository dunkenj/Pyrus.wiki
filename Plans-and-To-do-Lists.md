# Things to-do (either of us)

1. Tidy up mask functions: 
   - Fix inputs to whatever preferred usage.
   - Make function which calls all of the other mask functions. _(From testing, the separationMask function is by far the slowest so aggregating into a single loop structure will not save too much time. But feel free to copy them into one anyway. It will also be useful to keep a separate function for each in case they are changed individually, i.e. just changing the selection mask to recalculate for different mass bins -- Ken)_

2. Think about/start on weighting functions. 

   _May need to write a function for each of our respective photometry sources, i was thinking of using some combination of the segmentation and exposure maps to calculate my area corrections. UltraVISTA and UDS will have slightly different things available though -- Ken_

3. Finish functions for implementing Eqn.22 of Lopez-Sanjuan.

4. Implement errors on fm through either jackknife or bootstrap resampling.

## For Ken
1. Stuff

## For Carl
1. Other stuff