# Variants of the programs/libraries

FireCore can be generally used in two ways:
 * **stand-alone program with graphicsl user interface (GUI)**
    * see [tests/tMolGUIapp](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMolGUIapp) and [tests/tMolGUIapp_multi](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMolGUIapp_multi) for examples
 * **C library with python interface** (made using ctypes and tightly integrated with numpy)
   * see [tests/tMMFF](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMMFF), [tests/tMMFFsp3](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMMFFsp3) and [tests/tMMFFmulti](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMMFFmulti)

Currently there are multiple version of both the program and the library with gradually increasing complexity and added features. Nevertheless, all these variants mostly use class [MMFFsp3_loc](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MMFFsp3_loc.h) to solve bonding interactions, and [NBFF](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/NBFF.h) to solve no-bonding interactions. In addition classes [MMFFBuilder](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MMFFBuilder.h) and [MMFFparams](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MMFFparams.h) are used to automatically build and manipulate molecular topology and to assign atomic types and force-field parameters. 

  * Simplest version can relax just free standing molecules in vacuum () use class [MolWorld_sp3_simple](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MolWorld_sp3_simple.h) and can be used trough python interface [pyBall/MMFFsp3.py](https://github.com/ProkopHapala/FireCore/blob/master/pyBall/MMFFsp3.py) as shown in example directory [tests/tMMFFsp3](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMMFFsp3). It is intended mostly for rapid generation of small molecules and testing. It lacks paralezization, substrate etc.
  * full featured CPU based version of the program is using class [MolWorld_sp3](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/MolWorld_sp3.h) which can be run either using GUI [tests/tMolGUIapp](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMolGUIapp) or through python interface [tests/tMMFF](https://github.com/ProkopHapala/FireCore/tree/master/tests/tMMFF) which is implemented in [pyBall/MMFF.py](https://github.com/ProkopHapala/FireCore/blob/master/pyBall/MMFF.py). The main madification with respect to previous version is
    * Description of substrate (e.g. surface of ionic crystal) by grid-projected forcefied ([GridFF](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/molecular/GridFF.h))
 

### Standalone GUI program




### Python library