# Published in [HSB19](https://link.springer.com/chapter/10.1007%2F978-3-030-28042-0_10)
## Things that have been done:
### Models
* Generation of models (two-param, multiparam) (for not-bee case study)
  * synchronous: synchronous|synchronous 
  * semisynchronous: synchronous|asynchronous 
  * asynchronous: asynchronous|asynchronous 
### Properties
* PCTL
* Generator of reachability properties of respective BSCC 
### Data
* Data generated for 25 points for two_param 2,3,5,10,20,40 agents, 3500 runs
* Data generated for single point [0.4, 0.1, 0.2, ...] for multiparam 2,3,5,10 agents, 3500 runs

### Rational Functions
* Obtaining the polynomials (symbolic model checking)
  * using PRISM
  * using Storm (./storm-pars --prism)
  * results - see Table 1
* factorisation of functions using TBA

Polynomials: (BSCC/moments(up to second))  [-: not tried yet, ??: not checked yet]
Performed with Freya

|params            |     |      |      |     |      |      | two param  |    |    |    | multiparam |
|-------------------|:---:|:----:|:----:|:---:|:----:|:----:|:----------:|:--:|:--:|:--:|:----------:|
|type \ population |     |  2   |  3   |  5  |  10  |  20  |    40      | 3  | 5  | 10 |     20     |
|syn               |PRISM|  ok  |  ok  |  ok |  ok  |  ok  | ok / NullPointerExc| ok | ok | ok |     ok / -     |
|syn               |Storm|  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |     ok     |
|semisyn           |PRISM|  ok  |  ok  |  ok |  ok  |  ok  |   ok / -   | ok | ok | ok |     ??/-   |
|semisyn           |Storm|  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |  ok/Killed |
|asyn              |PRISM|  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |  OutOfMemoryError / ?? |
|asyn              |Storm|  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |   Killed   |


### Methods
* Space Refinement (Space Partioning)
  * using SMT solver (Z3) ref. as _Alg1-4_
  * using Interval algorithmics (sympy) ref. as _Alg5_
  * results - see Table 2
* Visualisation of Refinement 
   * 2D
   * overaprox. of more D (orthogonal hull)
* Space sampling - Grid (with chosen #samples in each dimension)
* Visualisation of Sampling
   * 2D 
   * moreD (scatter plot of points) 
* Using presampled space to refine (orthogonal hull + 1 sample distance)
* Performance tests for two param, alphas = [0.95] n_sampless = [100,1500,3500] depths = [12] epsilons = [10e-6] coverage_threshs = [0.95] populations = [2,3,5,10] methods = [2,3,4,5] sample_size = 1


Refinement (Performed with Freya)

|        |                  |      params      |   |   |   |    |    | two param |   |   | multiparam |
|--------|------------------|:----------------:|:-:|:-:|:-:|:--:|:--:|:---------:|:-:|:-:|:----------:|
| type   | alpha, n_samples | alg \ population | 2 | 3 | 5 | 10 | 20 |     40    | 3 | 5 |     10     |
|syn     |0,95; 100|1|1.77 - 9.49|0.11 - 8.1|0.14 - TO|14.68 - TO|
|        |          |2|0.41 - 5.41|0.11 - 9.99|0.14 - TO|1.57 - TO_2h|
|        |          |3|0.33 - 5.12|0.11 - 9.01|0.13 - TO|1.23 - TO_2h|
|        |          |4|0.4 - 5.07|0.14 - 8.82|0.15 - TO|1.57 - TO_2h|
|        |          |5|0.46 - 6.53|0.32 - 7.76|0.31 - 73.28|0.35 - 94.89|
|        |0,95; 1500|1|0.5 - 3.2|0.82 - 9.94|0.14 - 9.9|1.07 - TO|
|        |          |2|0.24 - 0.76|0.27 - 4.67|0.14 - 5.25|1.12 - 839.31|
|        |          |3|0.19 - 0.75|0.23 - 3.84|0.14 - 8.55|1.1 - 8.89|
|        |          |4|0.26 - 2.24|0.31 - 4.74|0.2 - 580.14|1.06 - TO_2h|
|        |          |5|0.2 - 1.6|0.19 - 2.35|0.23 - 8.91|0.26 - 86.32|
|        |0,95; 3500|1|-|0.28 - 1.61|0.35 - 3.14|0.3 - 6.72|
|        |          |2|0.29 - 5.47|0.29 - 7.87|0.12 - 9.57|0.64 - 90.16|
|        |          |3|0.22 - 0.62|0.24 - 1.83|0.13 - 9.18|0.66 - 93.04|
|        |          |4|0.21 - 0.5|0.23 - 1.4|0.12 - 7.27|0.67 - 65.5|
|        |          |5|0.25 - 0.73|0.31 - 1.96|0.15 - 7733.28|0.52 - TO_2h|
|semisyn |0,95; 100 |1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |0,95; 1500|1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |0,95; 3500|1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|asyn    |0,95; 100 |1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |0,95; 1500|1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |0,95; 3500|1|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |2|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |3|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |4|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |
|        |          |5|  -\|\|-   |  -\|\|-   |     -\|\|-   |   -\|\|-   |   -\|\|-   |   |   |   |   |   |



## Things to be done:

* see [issues](https://github.com/xhajnal/mpm/issues)
* ALSO SEE:
  * [Fig 06/06/19](https://drive.google.com/open?id=1EN56JYHgoZpN8d5MjrgTbkLBt0Leras-) 1,2,3,4,5 done
      * sat points only for population=2, true_point values should be used or the margin should be updated (because some true value for reaching BSCC is not within the interval created by the data (D4))