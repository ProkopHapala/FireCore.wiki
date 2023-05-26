* Tested on Computer in the offcie
* Tested with `MolWorld_sp3::run_omp()` with vdW switched off `run_omp( 500, opt.dt, 1e-6, 1000.0 );`

```
ORIGINAL    run_omp()	NOT	CONVERGED	in	500/500	E=0.731637	|F|=0.000622025	time=	2.86888	[ms](	5.73777	[us/500	iter])
SCOPED-VARS run_omp()	NOT	CONVERGED	in	500/500	E=0.731634	|F|=0.000214906	time=	2.85973	[ms](	5.71946	[us/500	iter])
FIX_NO_IFS  run_omp()	NOT	CONVERGED	in	500/500	E=0.731634	|F|=0.000244495	time=	2.81679	[ms](	5.63359	[us/500	iter])

```