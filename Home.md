# Project Updates
To solve a scalar wave equation using space-time discretization of the action.

## Laplace Equation
I wanted to test the implementation of the integration matrix, and then the boundary projection operator by solving the Laplace equation as a test case. 

Used two different methods to implement BCs:
> BCs used (1, 0, 1, 0) for (L, T, R, B) edges in both cases
1. Lagrange multipliers

The solution looks like something I'd expect. Haven't computed the error


![Eigen Values](https://github.com/soham1112/spacetime-discretization/blob/master/output/laplace_eigen_values.png)

2. Boundary projection operator

## Scalar wave equation
![Spacetime grid](https://github.com/soham1112/spacetime-discretization/blob/master/output/scalar_wave_solution.png)

![Eigen Values](https://github.com/soham1112/spacetime-discretization/blob/master/output/scalar_wave_eigen_values.png)
