## Introduction

Multiple Global Optimization algorithms for molecules, as well as other algorithms for exploration of configuration space require to (1) calculate distance between two molecular configurations in configuration-space and (2) calculate generalized spring-forces between these two configurations which keep them at certain fixed distance (not to close or not too far). Examples of these algorithms are:

1. [Minima Hopping](https://aip.scitation.org/doi/10.1063/1.1724816) and [Basin Hopping](https://arxiv.org/pdf/cond-mat/9803344.pdf) - Distance between two configurations is needed to estimate if we found new configuration or the same
2. [Dimer method](https://arxiv.org/abs/1910.05703) - Dimer methods finds softest degree of freedom (e.g. softest vibration mode) by relaxing two molecular configurations which are kept at fixed distance in configuration space.
3. [Nudged Elastic Band(NEB)](https://pubs.acs.org/doi/10.1021/acs.jctc.1c00462) - Chain of configurations is relaxed. We keep them at certain distance by springs. We also calculate force component tangential ($f^\parallel$) and perpendicur ($f^\perp$) to the chain.
4. [Metadynamics](https://en.wikipedia.org/wiki/Metadynamics) - We run molecular dynamics and remember history of previous states in configuration-space (${\vec R}_i$) the molecular trajectory. We add artificial energy term $E_i( {\vec R}_i )$ of Gaussian shape to the potential energy surface (PES) at positions of previous samples. During the molecular dynamics simulation motion of molecule is affected by forces (i.e. derivatives of PES) from all these additional Gaussians from history which push the molecule out from the area which it already explored. 

$$V_{Hist}({\vec R})= \sum_i{E_i(|{\vec R}-{\vec R_i}|}= \sum_i{\exp(- \frac{|{\vec R}-{\vec R_i}|^2}{\sigma_i^2})} $$

## Distances and Forces in Generalized coordinates

The distance between molecular configuration is rather ambiguous term which strongly depend on our goals and point-of-interest. For example, we may study molecule of DNA. We are interested if it forms *single-strand*, *double helix*, [A-,B- or Z- form](https://en.wikipedia.org/wiki/Nucleic_acid_secondary_structure#Secondary_structure_motifs), how are the basepairs aligned and oriented with respect to each other. We may be not interested in which exact orientation are the -OH groups on the ribose, or in which exact vibration state are the hydrogen atoms in C-H groups, since these degrees of freedom will average-out every few picoseconds.

The simplest definition of distance between two configurations $A$,$B$ is simply sum of squares of euclidean distances of atomic positions ${\vec r_i}$.

$$ R = \sqrt{ \sum_i{ | {\vec r_{A,i}} - {\vec r_{B,i}}  |^2  }} $$ 

 


## GPU Implementation