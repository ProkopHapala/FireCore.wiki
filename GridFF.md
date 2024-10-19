## Main Idea

In typically simulations involving molecules on substrate, the number of surface atoms is substantially higher than the number of atoms in molecule. Therefore the computational effort spend to evaluate pair-wise non-covalent interactions between atoms of the molecule and the substrate are typically a bottleneck in classical force-field simulations, as they are typically more numerous than molecule-to-molecule pairwise-atomic interactions. At the same time, for practical reason the many such simulations keep the substrate rigid. This makes the simulation behavior more controlable, and eliminates necessity to find or develop reliable classical froce-field parameters for the substrate, which are generally less developed than classical force-fields for organic molecules. 

With these assumptions, we can achieve substantial performance advantage and even improved accuracy by replacing pair-wise interactins of molecule atoms with substrate atoms, by interaction of the molecule atoms with a single potential $V(\vec{r}_i,T_i)$, where $\vec{r}_i$ is position of an atom and $T_i$ is atomic type. As long as the inter-atomic potentials are additive we can calculate such potential  $V(\vec{r}_i,T_i)$ simply by projecting the interaction energy on a 3D grid. This means to evaluate sum of interaction energy between all atoms of the substrate and the test atom $i$ with type $T_i$ placed to set of positions $\[ \vec{r}_i \]$. 

$V(\vec r_i,T_i)=\sum_j{ E_{i,j}(\vec r_i- \vec r_j|,T_i,T_j) }$


## Factorized Potentials

$$
E_{Morse} = \sum_j e_i e_j (  \exp(2k( |\vec{r} - \vec{r}_j| - R_i - R_j ) )  -  2 \exp(k(|\vec{r} - \vec{r}_j|- R_i - R_j ) )    ) \newline
$$

$$
E_{Pauli}    = e_i \sum_j e_j (  \exp(2k( |\vec{r} - \vec{r}_j| - R_i - R_j ) )  
=  e_i \exp(2kR_i) \sum_j e_j (  \exp(2k( |\vec{r} - \vec{r}_j| - R_j ) )
$$

$$
E_{Lond}  = -2 e_i \sum_j e_j  \exp(k( |\vec{r} - \vec{r}_j| - R_i - R_j ) )  
= -2 e_i \exp(kR_i) \sum_j e_j (  \exp(k( |\vec{r} - \vec{r}_j| - R_j ) )  
$$