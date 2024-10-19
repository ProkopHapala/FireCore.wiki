
## Grids seems shifted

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
        atoms_np[:,2] += self.gcl.dg[2] * (-1 + 4)   # NOTE / TODO : shi
```
