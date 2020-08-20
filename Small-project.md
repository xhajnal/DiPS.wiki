Specific Aims

*  Case study: Honeybees stinging response
  1. Comparative analysis of new models wrt. four methods. The planned analysis includes two
aspects:
      * (Model Selection) We plan to perform model selection over several assumptions on how the aggressiveness parameter depends on the amount of the pheromone amount (linear, sigmoidal or threshold dependency).
      * (Data representation) We plan different ways of encoding data into a temporal logic formula: currently, we encode each bin the histogram as a proportion variable, which makes it impractical as the population size increases. We plan to consider using a fixed
number of bins or a fixed number of first moments, regardless of the population size. These changes are expected to improve parameter inference as well as model selection, especially when data is noisy and/or scarce.
  
    We plan to publish the results of this analysis as a journal paper. -- see more [here](https://github.com/xhajnal/DiPS/wiki/Computational-Biology---10-bees) and [here](https://github.com/xhajnal/DiPS/wiki/BioJurnal---different-population-sizes)


* DiPS Tool: Improvements

1. Graphical user interface - To improve the usability of the tool, we would like to conduct user-
testing focusing on design, layout, readability, and also to query possible new features, potentially suggested by biologists.
   - [ ] user testing see -- #18

2. Performance/optimisation - To improve the applicability, this time aiming for scalability, we plan to optimise previously implemented parts. Parallelisation of the methods can bring an important efficiency improvement.
   - [x] coupling constraints from the intervals, 
   - [x] non-decreasing walk for Metropolis-Hasting optimised
   - [x] skipping recalculating of likelihood when we did not move

3. Adaptation - We plan to enable features which may arise for case study-specific tasks. For example, for the purpose of the honeybee case study, we implemented a regularisation requirement on top of the parameter search, constraining the parameter space to non-decreasing
values - see bee_optimise branch https://github.com/xhajnal/DiPS/tree/bee_optimise. 
   - [x] non-decreasing param for regression and Metropolis-Hastings

4. New features - We would like to explore features to make model selection easier. This can be achieved by introducing several measures over the parameter space, such as robustness or satisfaction degree.
    - [x] metadata visualisation for Metropolis-Hastings
    - [x] quantitative sampling