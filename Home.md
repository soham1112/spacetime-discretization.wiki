# Project Update
To solve a scalar wave equation using space-time discretization of the action.

## Laplace Equation
To test the implementation of the integration matrix, and then the boundary projection operator by solving the Laplace equation as a test case. 

Used two different methods to implement BCs:
> BCs used (1, 0, 1, 0) for (L, T, R, B) edges in both cases

### Lagrange multipliers

![Solution](https://github.com/soham1112/spacetime-discretization/blob/master/output/laplace_solution_3.png)

![Eigen Values](https://github.com/soham1112/spacetime-discretization/blob/master/output/laplace_eigen_values.png)

### Boundary projection operator

Here's the solution which looks very wrong:
![Solution](https://github.com/soham1112/spacetime-discretization/blob/master/output/laplace_solution_proj_2.png)

![Eigen Values](https://github.com/soham1112/spacetime-discretization/blob/master/output/laplace_eigen_values_proj.png)

## Scalar wave equation

Tried to implement BCs using a mixed approach:
* Dirichlet BCs on three sides using Lagrange multipliers
* Neumann BCs using the projection operator.

`FIXME`: **However, multiplying the matrix with the projection operator leads to a singular matrix!**

Hence, didn't multiply with the projection operator, but kept the 'b' vector intact. Here's the solution, which looks deceptively correct. 
### Boundary conditions

`u(0)       = np.exp(-(x)**2.0/2.0*25.0)`

`\dot(u)(0) = -0.004*x*np.exp(-(x)**2.0/2.0*25.0)`

### Results
For understanding the motion, look at the plots [here.](https://github.com/soham1112/spacetime-discretization/tree/master/output/motion)


![Spacetime grid](https://github.com/soham1112/spacetime-discretization/blob/master/output/scalar_wave_solution.png)

![Eigen Values](https://github.com/soham1112/spacetime-discretization/blob/master/output/scalar_wave_eigen_values.png)

