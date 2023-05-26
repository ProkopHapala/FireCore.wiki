* Tested on Computer in the offcie

## GPU

```
run_ocl_opt(nSys=20|iPara=2)	NOT-CONVERGED	in50steps	time	12.8106	[ms](	256.212	[us/step])	bGridFF=1	iSysFMax=8	dovdW=1
```

## CPU

* Tested with `MolWorld_sp3::run_omp()` with vdW switched off `run_omp( 500, opt.dt, 1e-6, 1000.0 );`

```
ORIGINAL    run_omp()	NOT	CONVERGED	in	500/500	E=0.731637	|F|=0.000622025	time=	2.86888	[ms](	5.73777	[us/500	iter])
SCOPED-VARS run_omp()	NOT	CONVERGED	in	500/500	E=0.731634	|F|=0.000214906	time=	2.85973	[ms](	5.71946	[us/500	iter])
FIX_NO_IFS  run_omp()	NOT	CONVERGED	in	500/500	E=0.731634	|F|=0.000244495	time=	2.81679	[ms](	5.63359	[us/500	iter])
```

FIX_NO_IFS:
```C++
    double eval_atom_opt(const int ia){
        double E=0;
        const Vec3d pa   = apos [ia]; 
        Vec3d       fa   = Vec3dZero;
        const int*  ings = neighs[ia].array;
        Vec3d* fbs  = fneigh   +ia*4;
        const Quat4d& apar  = apars[ia];
        const double  piC0  = apar.w;
        Quat4d  hs[4];
        Vec3d   f1,f2;

        // ========================= Bonds
        { // Bonds
            const Vec3d hpi = pipos[ia]; 
            Vec3d fpi       = Vec3dZero; 
            const int* ingC = neighCell[ia].array;
            const double* bK   = bKs      [ia].array;
            const double* bL   = bLs      [ia].array;
            const double* Kspi = Ksp      [ia].array;
            const double* Kppi = Kpp      [ia].array;
            Vec3d* fps  = fneighpi +ia*4;
            for(int i=0; i<4; i++){ fbs[i]=Vec3dZero; fps[i]=Vec3dZero; } // we initialize it here because of the break
            for(int i=0; i<4; i++){
                const int ing = ings[i];
                if(ing<0) break;
                const Vec3d  pi = apos[ing];
                Quat4d h; 
                h.f.set_sub( pi, pa );
                const int ipbc = ingC[i]; 
                h.f.add( shifts[ipbc] );
                const double l = h.f.normalize();
                h.e    = 1/l;
                hs [i] = h;
                if(ia<ing){   // we should avoid double counting because otherwise node atoms would be computed 2x, but capping only once
                    E+= evalBond( h.f, l-bL[i], bK[i], f1 ); fbs[i].sub(f1);  fa.add(f1);
                    const double kpp = Kppi[i];
                    if( (ing<nnode) && (kpp>1e-6) ){   // Only node atoms have pi-pi alignemnt interaction
                        E += evalPiAling( hpi, pipos[ing], 1., 1.,   kpp,       f1, f2 );   fpi.add(f1);  fps[i].add(f2);    
                    }
                } 
                const double ksp = Kspi[i];
                if( (ksp>1e-6) ){  
                    E += evalAngleCos( hpi, h.f      , 1., h.e, ksp, piC0, f1, f2 );   fpi.add(f1); fa.sub(f2);  fbs[i].add(f2);   
                }            
            }
            fpipos[ia]=fpi;
        } // Bonds


        // ========================= Angles
        const double R2damp=Rdamp*Rdamp;
        if(doAngles){
            const double ssK    = apar.z;
            const Vec2d  cs0_ss = Vec2d{apar.x,apar.y};
            const double ssC0   = cs0_ss.x*cs0_ss.x - cs0_ss.y*cs0_ss.y;   // cos(2x) = cos(x)^2 - sin(x)^2, because we store cos(ang0/2) to use in  evalAngleCosHalf
            int iang=0;
            for(int i=0; i<3; i++){
                int ing = ings[i];
                if(ing<0) break;
                const Quat4d& hi = hs[i];
                for(int j=i+1; j<4; j++){
                    int jng  = ings[j];
                    if(jng<0) break;
                    const Quat4d& hj = hs[j];    
                    E += evalAngleCosHalf( hi.f, hj.f,  hi.e, hj.e,  cs0_ss,  ssK, f1, f2 );
                    fa    .sub( f1+f2  );
                    fbs[i].add( f1     );
                    fbs[j].add( f2     );
                }
            }
        }  // doAngles
        fapos [ia]=fa; 
        return E;   
    }
```