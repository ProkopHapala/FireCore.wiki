
* Laptop at home:
   * Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz   (7/8 cores used)
   *  NVIDIA GeForce GTX 960M OpenCL1.2 5Compute-units @ 1176MHz   GLOBAL_MEM 4046MB LOCAL_MEM 48kB 

```
getBuffs(): nSys 40 nDOFs 207 nvecs 69  natoms 45 nnode 24 ncap 21 npi 24 nPBC{1,1,0}

mmff.run(10000,iParalel=-1)
rum_multi_serial(bOcl=0) CONVERGED in 1654/10000 nsteps |F|=0.000972228 time=31627.1[ms]
Py: time(optimizeLattice_1d) 34.6389[s]

mmff.run(10000,iParalel=0)
rum_omp_ocl(bOcl=0) CONVERGED in 1654/10000 nsteps |F|=0.000972228 time=9563.72[ms]
Py: time(optimizeLattice_1d) 10.1662[s]

mmff.run(10000,iParalel=1)
rum_omp_ocl(bOcl=1) CONVERGED in 1797/10000 nsteps |F|=0.000918641 time=1301.74[ms]
Py: time(optimizeLattice_1d) 1.16201[s]
```




```
getBuffs(): nSys 10 nDOFs 207 nvecs 69  natoms 45 nnode 24 ncap 21 npi 24 nPBC{1,1,0}

mmff.run(10000,iParalel=-1)
rum_multi_serial(bOcl=0) CONVERGED in 1654/10000 nsteps |F|=0.000972228 time=7654.02[ms]
Py: time(optimizeLattice_1d) 8.53864[s]


mmff.run(10000,iParalel=0)
rum_omp_ocl(bOcl=0) CONVERGED in 1654/10000 nsteps |F|=0.000972228 time=3878.08[ms]
Py: time(optimizeLattice_1d) 3.6377[s]

mmff.run(10000,iParalel=1)
rum_omp_ocl(bOcl=1) CONVERGED in 1797/10000 nsteps |F|=0.000918641 time=897.201[ms]
Py: time(optimizeLattice_1d) 0.811637[s]
```