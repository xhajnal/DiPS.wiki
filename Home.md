## Things that have been done:
* Generation of models and properties (two-param, multiparam) (for not-bee case study)
* Data generated for 25 points for two_param 2,3,5,10,20,40 agents, 3500 runs
* Data generated for single point [0.4, 0.1, 0.2, ...] for multiparam 2,3,5,10 agents, 3500 runs
* Obtaining the polynomials 
  * using PRISM
  * using Storm (./storm-pars --prism)
  * results - see Table 1
* Refinement
  * using SMT solver (Z3) ref. as _Alg1-4_
  * using Interval algorithmics (sympy) ref. as _Alg5_
  * results - see Table 2
* Visualisation of Refinement 
   * 2D
   * overaprox. of more D (orthogonal hull)
* Grid sampling (with chosen #samples in each dimension)
* Visualisation of Sampling
   * 2D 
   * moreD (scatter plot of points) 
* Using presampled space to refine (orthogonal hull + 1 sample distance)
* Performance tests for two param, alphas = [0.95] n_sampless = [100,1500,3500] depths = [12] epsilons = [10e-6] coverage_threshs = [0.95] populations = [2,3,5,10] methods = [2,3,4,5] sample_size = 1

Polynomials: (BSCC/moments(up to second))  [-: not tried yet, ??: not checked yet]

| params            |      |      |     |      |      | two param  |    |    |    | multiparam |
|-------------------|:----:|:----:|:---:|:----:|:----:|:----------:|:--:|:--:|:--:|:----------:|
| type \ population |  2   |  3   |  5  |  10  |  20  |    40      | 3  | 5  | 10 |     20     |
| syn  PRISM        |  ok  |  ok  |  ok |  ok  |  ok  | ok / NullPointerExc| ok | ok | ok |     ok / -     |
| syn Storm         |  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |     ok     |
| semisyn PRISM     |  ok  |  ok  |  ok |  ok  |  ok  |   ok / -   | ok | ok | ok |     ??/-   |
| semisyn Storm     |  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |  ok/Killed |
| asyn PRISM        |  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |  OutOfMemoryError / ?? |
| asyn Storm        |  ok  |  ok  |  ok |  ok  |  ok  |     ok     | ok | ok | ok |   Killed   |

Refinement

|         |                  |      params      |   |   |   |    |    | two param |   |   | multiparam |
|---------|------------------|:----------------:|:-:|:-:|:-:|:--:|:--:|:---------:|:-:|:-:|:----------:|
| type    | alpha, n_samples | alg \ population | 2 | 3 | 5 | 10 | 20 |     40    | 3 | 5 |     10     |
| syn     | 0,95 ; 100       |         1        | 1.77 - 9.49 |    |   |    |    |           |   |   |            |
|         |                  |         2        | 0.41 - 9.49  |   |   |    |    |           |   |   |            |
|         |                  |         3        | 0.33 - 9.49  |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 1500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 3500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
| semisyn | 0,95 ; 100       |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 1500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 3500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
| asyn    | 0,95 ; 100       |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 1500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |
|         | 0,95 ; 3500      |         1        |   |   |   |    |    |           |   |   |            |
|         |                  |         2        |   |   |   |    |    |           |   |   |            |
|         |                  |         3        |   |   |   |    |    |           |   |   |            |
|         |                  |         4        |   |   |   |    |    |           |   |   |            |
|         |                  |         5        |   |   |   |    |    |           |   |   |            |



## Things to be done:

* see [issues](https://github.com/xhajnal/mpm/issues)
* ALSO SEE:
  * [Fig 06/06/19](https://drive.google.com/open?id=1EN56JYHgoZpN8d5MjrgTbkLBt0Leras-) 1 done, 2 running