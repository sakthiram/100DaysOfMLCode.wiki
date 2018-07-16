# Week 1

* ### Supervised & Unsupervised learning examples
* ### [Linear Regression] Why is the cost function about the sum of SQUARES, rather than sum of absolute/cubes?
  * It isn't the only possible cost function, but it has many nice properties.
  * Overestimates (+) and Underestimates (-) are punished equally because of squaring.
  * Big errors gets punished more than small ones.
  * Squaring function is smooth & yields linear forms after differentiation. (nice for optimization)
  * "Convex" property => guarantees "global min" => algorithms will converge.
* ### [Linear Regression] Why can’t I use 4th powers in the cost function? Don’t they have the nice properties of squares?
  * Distance in Cartesian coordinates is found by `srqt(sum of squares of x,y,.. distances from origin)` (dist=error)
  * So 4th powers lack this property.
* ### Why does 1/(2 * m) make math easier?
  * When we differentiate the cost to calculate the gradient, we get a factor of 2 due to the exponent inside the sum. The two factors will cancel out, giving a slightly simpler formula