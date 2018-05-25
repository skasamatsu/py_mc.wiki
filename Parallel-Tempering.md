You can also perform replica exchange (a.k.a. parallel tempering) to speed up the sampling if you have many cpu cores available. 

### 2D Ising model example
A parallel tempering example for the 2D Ising model can be found in examples/ising2D_mpi.py. It can be run using MPI as

```
$ mpirun -np 24 python3 ising2D_mpi.py 24 1
```
where the final two command line arguments correspond to the number of replicas and the number of additional processes to spawn for the calculation of each replica.  In this example, all of the calculation is performed by the initial processes (no separate processes are spawned), so the final argument is ignored. "mpirun" should be replaced by whatever command to be used in your system for running MPI applications (e.g., mpiexec, mpijob, etc.). 

### Spinel cation sublattice degree of inversion using vasp-spawn functionality