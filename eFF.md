## Quick start

### Standalone graphical program

Once you compile the C++ subfolder (`FireCore/cpp/`) according to [Readme.md](https://github.com/ProkopHapala/FireCore#cc-modules-classical-forcefields-molecular-manipulation-grids-opencl-gui) navigate you can run `/FireCore/cpp/Build/sketches_SDL/Molecular/test_eFF_MD`. Hit `space` key to run the simulations. It presents H2O molecule hit by fast electron with speed ~50 [A/fs]. In real time are ploted components of energy and force acting of electrons and atoms.

![test_EFF_MD](https://user-images.githubusercontent.com/3408568/214890746-65b47b6c-c43f-4f42-bd7e-3b02d6758fab.png)

### Python

examples of running eFF library over python API are located in `tests/tEFF/`
    
* running `tests/tEFF/run.sh` will automatically recompile the `FireCore/cpp/Build/libs/Molecular/libeFF_lib.so` and than runs  `tests/tEFF/run.py`
* call function `relax_mol("H2O")` from withing the script `tests/tEFF/run.py` will relax H2O molecule starting from geometry in stored in `FireCore/cpp/sketches_SDL/Molecular/data/H2O.fgo`
   * it produces final relaxed structure in `tests/tEFF/H2O_relaxed.fgo` and relaxation trajectory `tests/tEFF/H2O_relax.xyz`
       *  `H2O_relax.xyz` can be visualized with [jmol](https://jmol.sourceforge.net/)
          * electrons are represented by heavy atoms (92 U for spin +1, and 109 Mt for spin -1)
             * Jmol visualizes  92U=spin_up as blue and 109Mt=spin_down as red. 
             * Electron radius saved as 6th columns in .xyz is also properly visualized in Jmol
          * number of atomss and electrons as well as components of total energy are stored in the comment (2nd) line of .xyz
          * see function EFF::to_xyz() in [cpp/common/molecular/eFF.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/eFF.h) for more information about the output .xyz trajectroy   
 
### Python API


### C++


## file locations location 