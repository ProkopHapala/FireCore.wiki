## Introduction

Multiple Global Optimization algorithms for molecules, as well as other algorithms for exploration of configuration space require to (1) calculate distance between two molecular configurations in configuration-space and (2) calculate generalized spring-forces between these two configurations which keep them at certain fixed distance (not to close or not too far). Examples of these algorithms are:

1. [Minima Hopping](https://aip.scitation.org/doi/10.1063/1.1724816) and [Basin Hopping](https://arxiv.org/pdf/cond-mat/9803344.pdf) - Distance between two configurations is needed to estimate if we found new configuration or the same
2. [Dimer method](https://arxiv.org/abs/1910.05703) - Dimer methods finds softest degree of freedom (e.g. softest vibration mode) by relaxing two molecular configurations which are kept at fixed distance in configuration space.
3. [Nudged Elastic Band(NEB)](https://pubs.acs.org/doi/10.1021/acs.jctc.1c00462) - Chain of configurations is relaxed. We keep them at certain distance by springs. We also calculate force component tangential ($f^\parallel$) and perpendicur ($f^\perp$) to the chain.
4. [Metadynamics](https://en.wikipedia.org/wiki/Metadynamics) - We run molecular dynamics and remember history of previous states in configuration-space (${\vec R}_i$) the molecular trajectory. We add artificial energy term $E_i( {\vec R}_i )$ of Gaussian shape to the potential energy surface (PES) at positions of previous samples. During the molecular dynamics simulation motion of molecule is affected by forces (i.e. derivatives of PES) from all these additional Gaussians from history which push the molecule out from the area which it already explored. 

$$V_{Hist}({\vec R})= \sum_i{E_i(|{\vec R}-{\vec R_i}|}= \sum_i{\exp(- \frac{|{\vec R}-{\vec R_i}|^2}{\sigma_i^2})} $$

## Distances and Forces in Generalized coordinates

The distance between molecular configuration is rather ambiguous term which strongly depend on our goals and point-of-interest. For example, we may study molecule of DNA. We are interested if it forms *single-strand*, *double helix*, [A-,B- or Z- form](https://en.wikipedia.org/wiki/Nucleic_acid_secondary_structure#Secondary_structure_motifs), how are the basepairs aligned and oriented with respect to each other. We may be not interested in which exact orientation are the -OH groups on the ribose, or in which exact vibration state are the hydrogen atoms in C-H groups, since these degrees of freedom will average-out every few picoseconds.

The simplest definition of distance between two configurations $A$,$B$ is simply euclidean distance calculated form all cartesian atomic positions ${\vec r_i}$.

$$ R = \sqrt{ \sum_i{ | {\vec r_{A,i}} - {\vec r_{B,i}}  |^2  }} $$ 

However this distance is problematic for many purposes. 

1. It is not invariant with respect to rigid translation and rotation of the whole molecule,
   * This is problem for molecule in vacuum or in solvent because rotated and translated molecule is physically still the same object.
   * However, if symmetry of space is broken, that this is actually useful feature. For example if we have molecule in external electric field or other force-field, such as molecule deposited on surface of solid material or molecules packed in crystal, energy and other physical properties of the molecule depend on its rotation and translation.  
2. It is not invariant with respect to permutation of equvalent atoms.  
   * This is generally a problem if we study chemical reactions at high temperature where chemical bonds can be broken and re-established. For example in melted iron. In that case we can find $N!$ equivalent local energy minima (where $N$ is number of iron atoms), which differ just by permutation of atomic indexed $i$ and our cartesian metric would not know they are actually the same. Already for 20 atoms we will have to explore 2.432902e+18 configurations. We will quickly run out of computer memory and time. 
   * This is actually not such a big problem for low temperature chemistry when we assume than bonding-topology of the  molecule (molecular graph) is preserved in all processes. Especially if we use classical force-field with fixed bonding topology. This means that we do not have to worry that e.g. in the molecule of adenine nitrogen atom N1 in the -NH2 group swap its place with nitrogen atom N2 in the pyridine group.
       * However, even it this case permutation symmetry may be problem if we have multiple equivalent groups. Trivial example may be swap of two hydrogen atoms in the -NH2 group, which can rather easily rotate.
3. Too sensitive to irrelevant atomic details. As we described on example of DNA, cartesian distance of atoms may be large for two molecular configurations just because all atoms are a little displaced from their position due to vibration or due to sigma-bond rotation of -OH,-NH2,-CH3 or other aliphatic groups. But we may be not interested in these degrees of freedom, and consider DNA to be in the same configuration whenever basepairs are in the same relative orientation (position & rotation) with respect to each other.  
4. For large systems with many configurations it may be relatively costly to store in memory positions of all atoms, and relatively costly to evaluate distance between all atoms. This is problem only when using fast forcefields, where we can easily explore thousands or even milions of configurations per second (using paralelized GPU hardware).
      
## Distance between Group poses

For our purposes will be more useful molecular configuration metric defined as sum of distances between poses (i.e. position and rotation) for selected chemical groups $g$ (i.e. sub-selection of atoms). Mathematically, for two molecular configurations $A,B$ we define metric $|A-B|$ as follows: 

$$ |A - B| = \sqrt{ \sum_g( |a_g - b_g|^2 } $$

where $a_g$ is pose of group $g$ in configuration $A$, and $b_g$ is pose of group $g$ in configuration $B$. We further define metric for two poses of group as follows:

$$ |a_g - b_g| = \sqrt{ | {\vec c}_{g,A} - {\vec c}_{g,B} |^2 + | {\vec O}_{g,A} - {\vec O}_{g,B} |^2 } $$

Where ${ \vec c }_{ g,A }$ is centroid (e.g. center of mass) of group $g$ in configuration $A$, and ${ \vec O }_{g,A}$ is orientation (rotation) of group $g$ in configuration $A$. 
 



[Implementation](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/Confs.h)
 
## GPU Implementation


## Relevant Codes

* [Confs.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/Confs.h)
* Older - ToDo: review
  * [AtomicConfiguration.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/AtomicConfiguration.h)
  * [MolecularConfiguration.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MolecularConfiguration.h)
  * [StructuralHistogram.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/StructuralHistogram.h)
  * [RBodyConfDyn.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/RBodyConfDyn.h)
  * [RigidBodyFF.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/RigidBodyFF.h)
