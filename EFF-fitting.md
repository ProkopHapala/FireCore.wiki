Electron Force-field fitting consist of two parts

1. Electron-Core interaction $$E_{ae}(r_{ae},s_e)$$ where $s_e$ is size of the electron blob (gaussian with), and $r_{ae}$ is the distance between electron and the nuclei.

2. Electron-Electron interaction $$E_{ij}(r_{ij},s_i,s_j)$$ depending on sizes $s_i,s_j$ of the two electrons $i,j$ and their distance $r_{ij}$. 

* From both of these function we should subtract uncontroversial therms like coulomb interaction which is physically defined by error-function $E^{COUL}(r_{ij},s_i,s_j) = erf(r,s_{ij})= \int_r \exp(-(r_{ij}/s_{ij})^2)$ where $s^2_{ij}=s_i^2+s_j^2$.
   * $\Delta E_{ae}=E_{ae} - E^{COUL}_{ae}$
      * $=E_{ae} - erf(r_{ae}, s_{e})$
   * $\Delta E_{ij}=E_{ij}-E^{COUL}_ij$ 
     * $=E_{ij}-erf(r_{ij},s_{ij})$
* These are two scalar functions depending on 2-3 scalar arguments, therefore these function can be easily tabulated and plotted in 2D resp. 3D.
* While Electron-Core interaction $\Delta E_{ae}$ is simpler (just 2D) it depends on the type of atoms (charge of nucleus or ion). Generally this function have a role of **pseudo-potential** as it incorporates interaction of valence electron with both nuclei and core electron shells.
   * This makes $\Delta E_{ae}$ the key quantity if we want to tune EFF to reproduce Poential energy surface (PES) of different molecules, since we can choose different $\Delta E_{ij}$ depending not only on element (H,C,O,N) but also on refined atomic types (e.g. H_COOH, N_pyridine, etc.)
* The Electron-Electron interaction $\Delta E_{ij}$ should be universal, in principle. Also tuning this larger 3D function would be more challanging (as it requires more parameters to describe and more training examples to cover). 
   * However, if needed it would be possible to modify this function slightly depending on type of nearby atoms.
      * For example, assuming this interactin comprise mainly of Pauli exclusion and exchange-interactoin, we can estimate the it is dominated by the center-point between the two electrons (as densities of both gaussian blobs decay rapidly). 
      * physically we can argue that modification of $\Delta E_{ij}$ is due to interference with other electrons at the location. The property of electron cloud at the location can be approximated by properties of the atom.
      * We can then evaluate correction ot this function from interpolating nearby atomic nuclei. Nevertheless such operatin is definitely much more costly, than incorpoeratin of atomic types in $\Delta E_{ae}$.   
     
