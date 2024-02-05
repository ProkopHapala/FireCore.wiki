* [Parallel C++: SIMD Intrinsics](https://www.youtube.com/watch?v=PuOGJ527k5E)
* [Using __m256d registers](https://stackoverflow.com/questions/12875325/using-m256d-registers)
* [intel intrinsics guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#)

### SIMD n-Body problem
   
* [Optimizing n-body simulation](https://stackoverflow.com/questions/59382071/optimizing-n-body-simulation)

```C++
#include <immintrin.h>

typedef __m256 real;
struct real3 { real x, y, z; };

// i had to make up a value
const __m256 SOFTENING_SQUARED = _mm256_set1_ps(1.23f); 

real3 bodyBodyInteraction(real iPosx, real iPosy, real iPosz, 
                          real jPosx, real jPosy, real jPosz, real jMass)
{
  real rx, ry, rz;

  rx = jPosx - iPosx;
  ry = jPosy - iPosy;
  rz = jPosz - iPosz;

  real distSqr = rx*rx+ry*ry+rz*rz;
  distSqr += SOFTENING_SQUARED;

  real s = jMass / (_mm256_sqrt_ps(distSqr) * distSqr);

  real3 f;
  f.x = rx * s;
  f.y = ry * s;
  f.z = rz * s;

  return f;
}
```