### Semiemperical Quantum Cemistry

* [SCINE - Sparrow](https://github.com/qcscine/sparrow)
   * [Ultra-fast semi-empirical quantum chemistry for high-throughput computational campaigns with Sparrow](https://aip.scitation.org/doi/10.1063/5.0136404)
* [[PYSEQM](https://github.com/lanl/PYSEQM)](https://github.com/lanl/PYSEQM) PyTORCH based Semiemperical Quantum Mechanics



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