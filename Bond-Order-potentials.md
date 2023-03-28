##ReaxFF

* [ReaxFF Wiki](https://en.wikipedia.org/wiki/ReaxFF#:~:text=ReaxFF%20(for%20%E2%80%9Creactive%20force%20field,applications%20is%20molecular%20dynamics%20simulations.)


## Simplet Bond-Order potential

$$ O_i  = \sum_j {\hat O}(r_{ij}) $$

$$ E_i = K (O_i - O_i^0)^2 $$

$$ F_{ij}(x_i) = \frac{ \partial  E_i(r_{ij}) }{ \partial x_i } $$

$$ F_{ij}(x_{ij}) = \frac{ \partial  E_i(r_{ij}) }{\partial O_i } \frac{\partial O_i(r_{ij}) }{\partial r_{ij}} \frac{\partial r_{ij} }{\partial x_{ij}} $$

$$ F_{ij}({\vec r}_{ij}) =  2 K (O_i - O_i^0) {\hat r}_{ij} \frac{ \partial O_i(r_{ij}) }{\partial r_{ij} } $$

Example `O(r)` of spline for Carbon-Carbon bond: 
```
x       y
-----------
1.10   4.0
1.20   3.0
1.34   2.0
1.53   1.0
1.8    0.4
2.5    0.05
3.8    0.0
```
visualize with [cubic-spline-interpolation web](https://tools.timodenk.com/cubic-spline-interpolation)


* After summing bond order over all atoms we find 4 atoms with highest bond order and calculate angular forces
* to guarantee that transition is smooth we calculate angles only on those who has bond-order `>0.1`
* Bond order operatpor `O(r)` has cutoff at the same distance as non-bonding potential (Lennard-Jones or Morse) becomes positive 