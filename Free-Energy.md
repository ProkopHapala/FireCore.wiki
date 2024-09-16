## Function Overview
`double compute_Free_energy(double l1, double l2, DistConstr *dc)`

### Description
This function computes the free energy difference (`deltaF`) between bounded and unbounded states defined by constrain distances (`l1` and `l2`) through a sequence of molecular dynamics simulations. The simulations are run with a distance constraint applied, and the free energy change is estimated using the Jarzynski equation, which relates work done on the system to changes in free energy.

### Parameters
`l1`: The initial distance for the simulation.
`l2`: The final distance for the simulation.
`dc`: A pointer to a DistConstr object that represents the distance constraint. The constraint is updated during the simulation to gradually increase the distance between l1 and l2.
