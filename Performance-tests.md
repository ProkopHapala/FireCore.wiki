

# CPU single-core `MMFFsp3_loc.h` (commit)

CPU: `16 core, AMD Ryzen 7 5800X, 2200/4850 Mhz`

## Test 1:  nHexadecan_dicarboxylic  50 atoms

command: `./MolGUIapp -x common_resources/nHexadecan_dicarboxylic -iParalel 0 -T 100 0.01 -verb 2 -perframe 2000`

run_no_omp() bPBC=0

```
bNonBondNeighs=0   22.612 us/iter    =  44224 iter/s
bNonBondNeighs=1   17.418 us/iter    =  57411 iter/s
no-NonBond          4.520 us/iter    = 221238 iter/s 
```

## Test 2:   polymer-2_new PBC 45 atoms

command:  `./$name -x common_resources/polymer-2_new   -iParalel 0 -T 100 0.01 -verb 2 -perframe 500`

run_no_omp() bPBC=1   nPBC{1,1,0};   i.e. 3x3 = 9 images

```
bNonBondNeighs=0       132.52 us/iter  =   7575 iter/s
bNonBondNeighs=1       101.50 us/iter  =   9852 iter/s
no-NonBond(no GridFF)    5.25 us/iter  = 190476 iter/s 
no-NonBond(+GridFF)      6.73 us/iter  = 148588 iter/s 
```
