### Semiemperical Quantum Cemistry

* [SCINE - Sparrow](https://github.com/qcscine/sparrow)
   * [Ultra-fast semi-empirical quantum chemistry for high-throughput computational campaigns with Sparrow](https://aip.scitation.org/doi/10.1063/5.0136404)
   * [SCINE - ReaDuct](https://github.com/qcscine/readuct) - SCINE ReaDuct is a command-line tool that allows you to carry out
     * single point calculations,
     * bond order calculations,
     * Hessian calculations,
     * structure optimizations,
     * single-ended transition state searches,
     * double-ended B-Spline transition state searches,
     * intrinsic reaction coordinate (IRC) calculations,
     * artificial force induced reaction (AFIR) calculations, and
     * Newton trajectory scans searching for transition state guesses.
* [PYSEQM](https://github.com/lanl/PYSEQM) PyTORCH based Semiemperical Quantum Mechanics)
* [Semiempirical Quantum Chemical Calculations Accelerated on a Hybrid Multicore CPU–GPU Computing Platform](https://pubs.acs.org/doi/10.1021/ct3001798)
* [GPU Linear Algebra Libraries and GPGPU Programming for Accelerating MOPAC Semiempirical Quantum Chemistry Calculations](https://pubs.acs.org/doi/10.1021/ct3004645)
* [Graphics Processing Unit-Accelerated Semiempirical Born Oppenheimer Molecular Dynamics Using PyTorch
](https://pubs.acs.org/doi/10.1021/acs.jctc.0c00243)
* [DFTB+, a software package for efficient approximate density functional theory based atomistic simulations](https://aip.scitation.org/doi/10.1063/1.5143190)

### Jmol Cheat-sheet

Startup settings:

make `~/home/bin/Jmol.defaults`
```
color measure black
background white
set perspectiveDepth OFF
set measurementUnits ANGSTROMS
label %a
set showAxes TRUE
```

make `~/home/bin/jmol_`
```
#bin/bash
jmol -script ~/bin/Jmol.default $1
```

Other usefull commands:
```
label %P     # display charges
```