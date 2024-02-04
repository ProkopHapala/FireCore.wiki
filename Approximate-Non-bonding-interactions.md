
## Constrains

* [Video Game Physics Tutorial - Part III: Constrained Rigid Body Simulation](https://www.toptal.com/game/video-game-physics-part-iii-constrained-rigid-body-simulation)
* [https://www.youtube.com/watch?v=TtgS-b191V0&t=55s](https://www.youtube.com/watch?v=TtgS-b191V0&t=55s)
* [Physics Constraints in Games Part 1 - Constraint Basics](https://www.youtube.com/watch?v=MTVdBgQY9LY)
* [Improving an Iterative Physics Solver Using a Direct Method](https://www.youtube.com/watch?v=P-WP1yMOkc4)
* [Improving Simulation and Performance with an Advanced Physics Solver](https://mizerski.medium.com/improving-simulation-and-performance-with-an-advanced-physics-solver-da071a98d35)
* [Rigid Body Simulation Basics — Part 1: From Newton’s Law to a Constrained Optimization Problem](https://betterprogramming.pub/rigid-body-simulation-basics-part-1-from-newtons-law-to-a-constrained-optimization-problem-fc3b2148ad5d)

### [ange-yaghi / egnine simulator ](https://github.com/ange-yaghi)
 * [simple-2d-constraint-solver](https://github.com/ange-yaghi/simple-2d-constraint-solver/tree/master/src)
 * [piranha: High Performance Scripting Interface](https://github.com/ange-yaghi/piranha)
 * [manta-ray path-tracer renderer](https://github.com/ange-yaghi/manta-ray)

### Ten Minutes Physics
* [Ten Minute Physics: 05 - The simplest possible physics simulation method](https://www.youtube.com/watch?v=qISgdDhdCro&list=PLfd9K5jHLvZC1dE_O68lc3Jf0kUvidYFr)
* [09 Getting ready to simulate the world with XPBD](https://www.youtube.com/watch?v=jrociOAYqxA&list=PLfd9K5jHLvZAxxOU41k4XRZth9mEynas5)

### Position Based Dynamics
* [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics)
* [BFU-Graphics/PositionBasedDynamics](https://github.com/BFU-Graphics/PositionBasedDynamics)
* [PBD Constraint Solver](https://github.com/jim-ec/constraint_solver)
* [Position Based Dynamics| Carman's Graphics Blog](https://carmencincotti.com/2022-07-11/position-based-dynamics/)
* Papers of Matthias Müller 
   * [Position Based Dynamics,(2006)](https://matthias-research.github.io/pages/publications/posBasedDyn.pdf)
   * [A Survey on Position Based Dynamics,(2017)](http://mmacklin.com/2017-EG-CourseNotes.pdf)
   * [Matthias Müller et al. 2020. Detailed Rigid Body Simulation with Extended Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDBodies.pdf)
   * [Miles Macklin et al. 2019. Small Steps in Physics Simulation](http://mmacklin.com/smallsteps.pdf)
   * [Matthias Müller et al. 2015. Position-Based Simulation Methods in Computer Graphics](http://mmacklin.com/EG2015PBD.pdf)
   * [Publications of M. Müller](https://matthias-research.github.io/pages/publications/publications.html)

# Projective Dynamics
* [Tiantian Liu: Projective Dynamics/Simulation](https://www.youtube.com/watch?v=4Vk7Ar3COJA)
  * [Fast Simulation of Mass-Spring Systems](https://tiantianliu.cn/papers/liu13fast/liu13fast.html) 
* [Sofien Bouaziz: Projective Dynamics: Fusing Constraint Projections for Fast Simulation ](https://www.youtube.com/watch?v=TkzmqAgcilU)
  * [Projective Dynamics: Fusing Constraint Projections for Fast Simulation](https://www.projectivedynamics.org/Projective_Dynamics/index.html)
* Papers of [Marco Fratarcangeli](https://mfratarcangeli.github.io/)
  * [Scalable Partitioning for Parallel Position Based Dynamics](https://mfratarcangeli.github.io/publication/eg2015/)
  * [Parallel iterative solvers for real-time elastic deformations](https://mfratarcangeli.github.io/publication/sa2018course/)
  * [Vivace: a Practical Gauss-Seidel Method for Stable Soft Body Dynamics](https://mfratarcangeli.github.io/publication/sigasia2016/)



As is show in section 1.3.2 The Global Solve and 1.3.3 A Simple Example of the paper [Scalable Partitioning for Parallel Position Based Dynamics,Fratarcangeli (2018)](https://mfratarcangeli.github.io/publication/eg2015/) the final system $A x = b$ is as follows:
$$
A_ii = 
A_ij = 
b_i  = 
$$



### Projected Gauss Seidel

* Note - Gauss Seidel contains masses ( heavier elements move less )
* [Coumans_Erwin_Physics_for_Game](https://ubm-twvideo01.s3.amazonaws.com/o1/vault/GDC2014/Presentations/Coumans_Erwin_Physics_for_Game.pdf)
```C++
// --- slide 37 in https://ubm-twvideo01.s3.amazonaws.com/o1/vault/GDC2014/Presentations/Coumans_Erwin_Physics_for_Game.pdf
for (int k = 0; k <numIterations; k++){
  for (i = 0; i <numRows; i++){
    delta = 0.0f;
    for (j = 0; j<numRows; j++){ if(j!=i) delta += A(i,j) * x[j]; }
    float aDiag = A(i,i);
    x [i] = (b [i] - delta) / A(i,i);
    // Projected Inequality constrains - this separates Projected Gauss Seidel from normal Gauss-Seidel
    if (x[i]<lo[i]) x[i]=lo[i];
    if (x[i]>hi[i]) x[i]=hi[i];
  }
}
```

* [BulletDynamics/MLCPSolvers/btSolveProjectedGaussSeidel.h](https://github.com/bulletphysics/bullet3/blob/master/src/BulletDynamics/MLCPSolvers/btSolveProjectedGaussSeidel.h)
* [Non-linear Gauss-Seidel solver](https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=11675&sid=01b3b32216e8850051153abc2652694b)
* [Parallel projected Gauss-Seidel
solver for large-scale granular matter](https://www.diva-portal.org/smash/get/diva2:695410/FULLTEXT01.pdf)
* [Comparison between Projected Gauss-Seidel and Sequential Impulse Solvers for Real-Time Physics Simulations, Marijn Tamis, 2015](http://www.mft-spirit.nl/files/MTamis_PGS_SI_Comparison.pdf)

#### PGSImpulse Solver
* [Simbody/src/PGSImpulseSolver.cpp](https://github.com/simbody/simbody/tree/master/Simbody/src)
/PGSImpulseSolver.cpp](https://github.com/simbody/simbody/blob/master/Simbody/src/PGSImpulseSolver.cpp)
* [dart/lcpsolver/Lemke.cpp](https://github.com/dartsim/dart/blob/release-6.13/dart/lcpsolver/Lemke.cpp)

#### Parallelization of Gauss-Seidel

* [Eric Arnebäck: Parallelizing the Gauss-Seidel Method using Graph Coloring](https://erkaman.github.io/posts/gauss_seidel_graph_coloring.html)
* [OpenMP: Parallelization of Gauss-Seidel with red-black and diagonal methods](https://www.youtube.com/watch?v=GumoLpdcYgg)
   * [Vivace: a Practical Gauss-Seidel Method for Stable Soft Body Dynamics](https://mfratarcangeli.github.io/publication/sigasia2016/)
      * [Vivace: a Practical Gauss-Seidel Method for Stable Soft Body Dynamic](https://mfratarcangeli.github.io/pdf/sigasia16.fratarcangeli.pdf)
   * [Red-Black Ordering | Lecture 67 | Numerical Methods for Engineering](https://www.youtube.com/watch?v=giTZ89q-Bpk) 
   * [The Gauss-Seidel and Jacobi Methods for Solving Linear Systems](https://erkaman.github.io/posts/jacobi_and_gauss_seidel.html)
#### Conjugate Gradient Solver:


* [Conjugate Gradient based MLCP solver source](https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=11974&sid=fd3ef3a18e2b2fec0a3baeff2d57bad2)
   * [physics_playground](https://github.com/avoroshilov/physics_playground/blob/master/vkEngine/source/sim.h)

#### Sparse Cholesky decomposition

The matrix A (in system A*x=b) in  [Projective Dynamics](https://www.projectivedynamics.org/Projective_Dynamics/index.html) constriant solver depends only on the topology (connectivity of the vertexes), therefore it is efficient to pre-factor it using [Cholesky decomposition](https://en.wikipedia.org/wiki/Cholesky_decomposition). On top of that the matrix is sparse. We would like to exploit this sparsity and prevent desifying of the matrix during the factorization.
* [Cholesky decomposition of sparse matrices using permutation matrices](https://stackoverflow.com/questions/29603982/cholesky-decomposition-of-sparse-matrices-using-permutation-matrices)
* [Cuthill–McKee algorithm](https://en.wikipedia.org/wiki/Cuthill%E2%80%93McKee_algorithm)
  * [Tutorial: Bandwidth reduction - The CutHill-McKee Algorithm](https://ciprian-zavoianu.blogspot.com/2009/01/project-bandwidth-reduction.html)
* [Minimum degree algorithm](https://en.wikipedia.org/wiki/Minimum_degree_algorithm)
  * [A Fast Minimum Degree Algorithm and Matching Lower Bound,(2021)](https://epubs.siam.org/doi/10.1137/1.9781611976465.45) 

