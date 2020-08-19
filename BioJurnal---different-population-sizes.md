## Done (marked with * or [x]) or Started (marked with[ ])

### Models
* New models with parametrisation = (r0, r1, .... , rn-1)
  - [x] synchronous: synchronous|synchronous - design, generator
  - [x] semisynchronous: synchronous|asynchronous - design, generator
  - [ ] asynchronous: asynchronous|asynchronous
     - [x] design
     - [ ] generator - NOT NOW

* Model selection 
  * create hypotheses
    - [x] linear model
    - [ ] sigmoidal model - under construction


### Properties
  - [x] reachability of respective BSCC

### Rational functions
  - [x] synchronous 2,5,10,15,20

### Data
* Data encoding
  - [x] default - multinomial (counting all outcomes)
  - [x] bins
     - [x] obtain data in the form of 4 bins
     - [x] obtain rat. function in the form of 4 bins
     - [x] create intervals 
  - [ ] moments - Find confidence intervals for higher moments @Tanja (not in Baron book)
     - [x] find out how many moments do we need
        - [x] equal to the number of params
     - [ ] obtain data moments - easy
     - [ ] obtain rat. functions moments - easy
     - [ ] create intervals  - CI?

### Analysis
* Sampling of white space of new models 

* Default model 
   * regression - 2,5,10 bees -TBD check settings @Tanja @Morgane
   * regression, NON DECREASING - 2,5,10 bees  @Tanja @Morgane
   * Sampling - 2,5 bees -TBD check settings @Tanja @Morgane
   * refinement - 2 bees -TBD check settings @Tanja @Morgane
   * MH - 2,5,10 bees -TBD check settings @Tanja @Morgane
   * MH, NON DECREASING- 2,5,10 bees -TBD check settings  @Tanja @Morgane
* Linear Model
   * regression - 2,5,10 bees -TBD check settings  @Tanja @Morgane
   * refinement - 2,5,10 bees -TBD check settings @Tanja @Morgane
   * MH - 2,5,10 bees -TBD check settings @Tanja @Morgane
* Linear Model 4 baskets
   * regression - 5,10 bees -TBD check settings  @Tanja @Morgane
   * refinement - 5,10 bees -TBD check settings @Tanja @Morgane
   * MH - 5,10 bees -TBD check settings @Tanja @Morgane
- [ ] Linear Moments
- [ ] Sigmoidal model - TBD discuss model  @Tanja @Morgane

* scaling according to the method, setting, and pop.size
  - [ ] as soon as the analysis is done

* show results as line scatter plot:
   * single point of regression
   * sat point of sampling
   * sampling of safe space
   * a point from the most yellow bin by accepted not burned points of MH  


### Tool
* Implement non-decreasing constraints on parameters
  - [x] regression, MH



## To be Done / Blocking issues
- [ ] Discuss Sigmoidal model - see #18   UNTIL May (started before on 14th June)
- [ ] Discuss Analysis settings - see #18  UNTIL May (started on 20th November)
- [ ] Discuss Metropolis-Hastings code - see #18  UNTIL JUNE (started on 16th June) 
- [ ] Discuss data encoding - see #18 UNTIL JULY (started before 20th May)
- [ ] Discuss confidence level and interval computation - see #18 UNTIL 15th August (started on 16th June)

- [ ] finish the analysis @ 2 weeks/month after discussion finished 
- [ ] do the analysis for the aggressive bees (different data) @Morgane  @ 2weeks after analysis finished
- [ ] write the paper @ 1-2 months after analysis finished

## Future work