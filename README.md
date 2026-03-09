# Proximal Methods: Projected Gradient on a Disk Constraint

This repository contains a notebook-based implementation of a constrained optimization workflow using Projected Gradient, presented as a special case of Proximal Gradient methods.

The notebook solves two 2D test problems under a circular feasibility constraint:

- Beale function
- Himmelblau function

## Goal

We consider the constrained problem

$$
\min f(x) \quad \text{s.t. } x \in C
$$

with $C$ equal to the unit disk centered at the origin. The method is:

$$
x_{k+1} = P_C\left(x_k - \alpha_k \nabla f(x_k)\right)
$$

where $P_C$ is the projection onto the feasible set and $\alpha_k$ is selected with Armijo backtracking.

## Dependencies

The notebook uses only:

- numpy
- matplotlib