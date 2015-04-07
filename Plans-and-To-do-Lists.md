# Things to-do (either of us)

+ Enforce and interpolate the M(z) and P(z) to be on the same redshift grid.
+ Implement SAM input and document required format.
+ Are there any parts of the code we can speed up using multiprocessing or vectorisation?
+ Complete and polish documentation.

***

1. Tidy up mask functions: 
   - ~~Fix inputs to whatever preferred usage.~~
   - ~~Make function which calls all of the other mask functions.~~


2. Think about/start on weighting functions.
   - _May need to write a function for each of our respective photometry sources, i was thinking of using some combination of the segmentation and exposure maps to calculate my area corrections. UltraVISTA and UDS will have slightly different things available though -- Ken_
       - OSR -- done
       - Area weights -- done for RA,Dec sources. Not implemented for x,y sources.

3. ~~Finish functions for implementing Eqn.22 of Lopez-Sanjuan.~~

4. ~~Implement errors on fm through either jackknife or bootstrap resampling.~~ Bootstrap done. Needs testing.

5. ~~Carl :- Implement odds cut for whole sample (as done in Lopez-Sanjuan). Either need to create function which goes through and calculates the odds for all the galaxies and then applies that mask to the full and initial sample lists before any of the matching is done. OR - make a separate function/class within the module which outputs a boolean array, which we then give as input to a Pairs class.~~

6. Weight pairs of galaxies by the fraction of 1:4 search area covered by the mass completeness limit of the survey.
   - _Implement Eq. 20, 24 of Patton et al. (2000)_