##ReaxFF

* [ReaxFF Wiki](https://en.wikipedia.org/wiki/ReaxFF#:~:text=ReaxFF%20(for%20%E2%80%9Creactive%20force%20field,applications%20is%20molecular%20dynamics%20simulations.)


## Simplet Bond-Order potential

$$ O_i  = \sum_j {\hat O}(r_{ij}) $$

$$ EO_i = KO_i (O_i - O_i^0 )^2 $$

$$ FO_ij_x = \partial{ EO_i(r_ij) }/\partial{x_i} $$


Example `O(r)` of spline for Carbon: 
```
1.10 4.0
1.20 3.0
1.34 2.0
1.53 1.0
1.8 0.4
2.5 0.05
3.8 0.0
```
visualize with [cubic-spline-interpolation web](https://tools.timodenk.com/cubic-spline-interpolation)