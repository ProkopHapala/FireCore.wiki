

# CPU single-core `MMFFsp3_loc.h` ([commit](https://github.com/ProkopHapala/FireCore/commit/6a472a34d3ad97a9d2cca5ec5f1ca8f92e1bc7d2))

CPU: `16 core, AMD Ryzen 7 5800X, 2200/4850 Mhz`

## Test 1:  nHexadecan_dicarboxylic  50 atoms using MMFFsp3

command: `./MolGUIapp -x common_resources/nHexadecan_dicarboxylic -iParalel 0 -T 100 0.01 -verb 2 -perframe 2000`

NOTES: `run_no_omp() bPBC=0`


```
bNonBondNeighs=0   22.612 us/iter    =  44224 iter/s
bNonBondNeighs=1   17.418 us/iter    =  57411 iter/s
no-NonBond          4.520 us/iter    = 221238 iter/s 
```

## Test 1b:  nHexadecan_dicarboxylic  50 atoms  using UFF
command: `./$name -x common_resources/nHexadecan_dicarboxylic -uff -iParalel 0 -T 100 0.01 -verb 2 -perframe 2000`

```
bNonBondNeighs=0   26.90 us/iter    =  37174 iter/s
bNonBondNeighs=1   21.88 us/iter    =  45703 iter/s
no-NonBond          7.60 us/iter    = 131578 iter/s 
```

## Test 2:   polymer-2_new PBC 45 atoms

command:  `./MolGUIapp -x common_resources/polymer-2_new -g common_resources/NaCl_1x1_L2  -iParalel 0 -T 100 0.01 -verb 2 -perframe 500`

NOTES: `run_no_omp() bPBC=1   nPBC{1,1,0};   i.e. 3x3 = 9 images`

```
bNonBondNeighs=0                          132.52 us/iter  =   7575 iter/s
bNonBondNeighs=1                          101.50 us/iter  =   9852 iter/s
no-NonBond(no GridFF)                       5.25 us/iter  = 190476 iter/s 
no-NonBond(+GridFF/triliner)                6.73 us/iter  = 148588 iter/s 
no-NonBond(+GridFF/triliner)(no termostat)  5.26 us/iter  = 190114 iter/s 
no-NonBond(+GridFF/tricubic)                9.58 us/iter  = 104384 iter/s 
```
