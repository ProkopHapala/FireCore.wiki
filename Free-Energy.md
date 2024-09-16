## Function Overview
`double compute_Free_energy(double l1, double l2, DistConstr *dc)`

### Description
This function computes the free energy difference (`deltaF`) between bounded and unbounded states defined by constrain distances (`l1` and `l2`) through a sequence of molecular dynamics simulations. The simulations are run with a distance constraint applied, and the free energy change is estimated using the Jarzynski equation, which relates work done on the system to changes in free energy.

### Parameters
`l1`: The initial distance for the simulation.
`l2`: The final distance for the simulation.
`dc`: A pointer to a DistConstr object that represents the distance constraint. The constraint is updated during the simulation to gradually increase the distance between l1 and l2.

### Detailed Explanation
1. Initialization:

The function first sets up some essential parameters:
nbStep = 100: The number of distance steps between l1 and l2.
nMDSteps = 1000: The number of molecular dynamics steps for each distance increment.
The temperature T is set temporarily to a value (go.T_target = 10). This value should ideally be set by the user beforehand.
Langevin dynamics is enabled by setting go.bExploring = 1.
System Equilibration:

Before performing any measurements, the system is equilibrated by calling the run_omp function. This function performs an initial run of molecular dynamics with a specific number of steps (nMDSteps = 1000), time step (0.05), friction coefficient, and other parameters. At this point, no forces or energy are recorded.
Distance and Free Energy Calculation:

The range of distances between l1 and l2 is divided into nbStep equal increments (d = (l2 - l1) / nbStep).
For each step i, the distance constraint (dc) is updated by incrementing it by d.
Molecular dynamics simulations are performed at each distance by calling run_omp, which stores the computed forces (Forces) and energies (Es).
Partition Function Calculation:

The partition function is computed by summing the Boltzmann factors for all forces (Forces[j]) over the nMDSteps. The formula used is:
cpp
Zkopírovat kód
partitionFunction += exp(-Forces[j] * d / (T * const_kB));
where:
Forces[j]: Force at MD step j.
T: Temperature.
const_kB: Boltzmann constant.
Free Energy Calculation using the Jarzynski Equation:

The free energy change is computed incrementally using the Jarzynski equation:
cpp
Zkopírovat kód
deltaF += -T * const_kB * log(partitionFunction);
The equation converts the partition function into the free energy difference for the current distance step.
Averaging Forces and Energies:

The average force (Force[i]) and energy (E[i]) for each step are calculated by taking the mean of the respective values over all MD steps.
These averages are printed for each step:
cpp
Zkopírovat kód
printf("Force[%d] = %g, E[%d] = %g\n", i, Force[i], i, E[i]);
Return:

After all distance steps are completed, the accumulated free energy change (deltaF) is returned.