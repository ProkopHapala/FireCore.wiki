
## Motivation 

### Motivation 1: accuracy, consistency & convergnece

* FireCore use grid accelerated forcefield (GridFF) for acceleration of interaction of molecules with rigid substrate and for simulation of AFM images.
* GridFF aims to inteprpolate on only nergy (potential) but more importaintly the forces (i.e. derivative of energy with respect to position of particle) which are used for optimization of molecular geometry or running molecular dynamics. 
* Original version of GridFF uses **trilinear interpolation of both Energy and Forces**, where each component of force is interpolated independnetly.
  * The advantage of this algorithm is that it is numerically **simple to implement**, **fast and highly paralel** (vectorized).
  *   A disadvantage is that energy and force are not exactly consistent (i.e. **force is not exactly derivative of the energy**), because both energy and force are piecewise linar functions while, derivatiwe of piecewise energy would be piecewise constant (i.e. step-function like staircase; such function would be not sooth making convergence of relaxation almost impossible)
    * The problem with this inconsistency is that **the interpolated forcefield is not necessarily conservative** (resp. that it has zero rotation in terms of vector fied analysis). Unlike, forcefield which is exact derivative of a scalar potential function, which is mathematically guarantied to be conservative with zero rotation. 
       * This means that particle in such non-conservative forcefield may forever move around (e.g. in some closed orbit) and never converge to minimim (e.g. like some dust particle in vortex of a liquid).
   * I was suspiciios there may be such problem for long time, but I did not encounter it in practice up to recently.
   * Recencly I found I'm not able to converge some organic molecules on NaCl substrate with GridFF to lower residual forces than $F_{conv} < 10^{-3}$ [eV/A].     

### Motivation 2 - memory requirement & speed

* Trilinear interpolator of force needs to store both energy and force independently, although a the physical information is already in the potential (if we assume the forces are exactly derivative of the potential). This means that the forcefield require 4x more memory. Especially on GPU this may be relevant (assuming each  $1 nm^3$ of grid with spacing $0.1$ A require 1 million gridpoints, with 8 bytes per double, and 4 different forces (Pauli, Londo, Coulomb, Hbond), this is $100^3 * 16*8*4*4 = 2$ GB of VRAM per $1 nm^3$). it can la
 