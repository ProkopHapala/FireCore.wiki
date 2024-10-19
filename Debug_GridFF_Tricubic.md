
## Grids seems shifted

### Charge Grid

* `GridFF::tryLoadGridFF_potentials()` in `GridFF.h`
```C++
std::vector<Vec3d>  ps(natoms_); for( int i=0; i<natoms_; i++ ){  Vec3d p=apos_[i];  p.z-=grid.dCell.c.z; ps[i]=p; } // NOTE: For some unknown reason we have to shift atoms by 1 pixel in z-direction (perhaps something about grid alignement)
```

But even I overcome this, there is still some additional shift

* This shift does not depend on `niter` in `laplace_real_loop_inert()`
