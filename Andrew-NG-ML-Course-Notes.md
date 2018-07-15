# Week 1

* ### Supervised & Unsupervised learning examples
* ### [Linear Regression] Why is the cost function about the sum of SQUARES, rather than sum of absolute/cubes?
  * It isn't the only possible cost function, but it has many nice properties.
  * Overestimates (+) and Underestimates (-) are punished equally because of squaring.
  * Big errors gets punished more than small ones.
  * Squaring function is smooth & yields linear forms after differentiation. (nice for optimization)
  * "Convex" property => guarantees "global min" => algorithms will converge.