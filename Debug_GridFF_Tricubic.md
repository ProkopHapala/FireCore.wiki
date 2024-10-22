
## GridFF surface offset(s)

```C++
inline Quat4d getForce_Bspline( Vec3d p, const Quat4d& PLQH, bool bSurf=true ) const {
    //p.sub(shift0);
    p.sub(grid.pos0);   // HERE    shift here
    grid.diCell.dot_to( p, t );
    Quat4d fe = Bspline::fe3d_pbc_comb3( t, grid.n, Bspline_PLQ, PLQH.f, cubic_xqis, cubic_yqis ); 
    // ...
}
```

```C++
    void evalBsplineRef(int natoms_, Vec3d * apos_, Quat4d * REQs_, double* VPaul, double* VLond, double* VCoul ){
        // ...
        for(int i=0; i<ntot; i++){
            const Vec3d pos = grid.pos0 + grid.dCell.c*iz + grid.dCell.b*iy + grid.dCell.a*ix;
            Quat4d qp,ql;evalGridFFPoint_Mors( npbc_mors, shift_mors,  natoms_, apos_, REQs_, pos, qp, ql );
            // ...
        }
        // ...
    }
```


## Grids seems shifted by few pixels

### Charge Grid

* `GridFF::tryLoadGridFF_potentials()` in `GridFF.h`
```C++
std::vector<Vec3d>  ps(natoms_); for( int i=0; i<natoms_; i++ ){  Vec3d p=apos_[i];  p.z-=grid.dCell.c.z; ps[i]=p; } // NOTE: For some unknown reason we have to shift atoms by 1 pixel in z-direction (perhaps something about grid alignement)
```

But even I overcome this, there is still some additional shift

* This shift does not depend on `niter` in `laplace_real_loop_inert()` 


Se this block in `print( "GridFF_cl::makeCoulombEwald_slab() " )` in `/pyBall/OCL/GridFF.py`

```python
# NOTE / TODO : This is strange, not sure why we need to shift the coordinates
atoms_np[:,0] += self.gcl.dg[0] * 1 
atoms_np[:,1] += self.gcl.dg[1] * 1
atoms_np[:,2] += self.gcl.dg[2] * (-1 + 4)   # NOTE / TODO : shift -1 is because we do the same shift on CPU (in GridFF::tryLoadGridFF_potentials() ), this make sure that Qgrid_gpu and Qgrid_cpu are the same.   But align V_Coul with CPU we need to shift by 4 (see below)
```
