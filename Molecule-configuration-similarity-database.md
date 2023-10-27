## Introduction

In order to find global minimum structure (i.e. Global Optimization) or map potential energy surface (PES) of a molecule e.g. to estimate the configuration entropy or to prepare training configurations for fitting of a force-field, we need to evaluate large number of molecular configurations. Most of algorithms for configuration sampling visit the same area of configuration space repeatedly, therefore it is useful to be able to check whether the new configurations are similar to those already sampled. This ability can significantly speed up some global optimization and configuration sampling algorithm, as well as to prepare more balanced and representative statistics about the PES (for training force-fied and entropy estimation).

However robust and accurate comparison of two general structures may be rather demanding. Assuming that configuration sampling using classical force-field can easily generate millions of different structures, comparison between the new structure and all structures in the memory may easily become a bottleneck. Therefore it make sense to think about clever accelerated schemes for matching of structures and quarrying from a database. This algorithms will significantly differ depending on assumptions about symmetries and invariant degrees of freedom in the molecule.

## Fixed topology and permutation invariance

## Orientation invariance (molecule vs lattice)
   