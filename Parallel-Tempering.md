You can also perform replica exchange (a.k.a. parallel tempering) to speed up the sampling if you have many cpu cores available. 

## 2D Ising model example
A parallel tempering example for the 2D Ising model can be found in examples/ising2D_mpi.py. It can be run using MPI as

```
$ mpirun -np 24 python3 ising2D_mpi.py 24 1
```
where the final two command line arguments correspond to the number of replicas and the number of additional processes to spawn for the calculation of each replica.  In this example, all of the calculation is performed by the initial processes (no separate processes are spawned), so the final argument is ignored. "mpirun" should be replaced by whatever command to be used in your system for running MPI applications (e.g., mpiexec, mpijob, etc.). 

## Spinel degree of inversion example
(This example requires a slightly modified VASP binary. Please ask Shusuke Kasamatsu for details.)
This example can be found in examples/dft_latgas_spinel/spinel_catmix.py. It may be run as 
```
$ mpijob -spawn -np 24 python3 spinel_catmix.py 12 24
```
where the -spawn option is necessary in some MPI implementations to allow for the use of MPI process spawning functionality which is used in this example. This starts up 24 MPI processes, half of which is assigned to sampler processes that are responsible for each replica. The remaining half does nothing (more on this below). Each sampler process spawns 24 processes respectively to perform parallel VASP runs at each Monte Carlo step.  Also, the user must make sure to request enough CPU resources when using a job scheduler (such as PBS). The maximum number of processes that will run is the number of inital MPI processes (set by the -np option) plus the number of replicas multiplied by the number of spawnee processes. In the above example, the maximum number of processes is 24 + 12*24 = 312 processes, so make sure that you request enough CPU resources so that 312 processes will fit.

### Process placement
![Placement with placeholders](proc_place1.png)
It is recommended to take into account the process placement scheme of your system when specifying the number of processes, the number of replicas, and the number of spawnee processes. The placement scheme may differ from system to system, and different supercomputer sites provide different ways to control the placement of MPI processes on physical CPU cores.
The default placement scheme on System B at ISSP, UTokyo, is "pack", i.e., MPI processes are packed close together so that adjacent MPI ranks reside on adjacent CPU cores. In this case, it is recommended to set the number of processes (-np N) to integer multiples of the number of cores per node. 
This is explained as follows (also see above figure).
In the above example, 24 MPI processes are started up first. The 24 processes all reside on one node. 12 of them work as "samplers" for each of the 12 replicas. The remaining 12 processes are set asleep and act as placeholders. Each of the samplers spawns VASP with 24 MPI processes. Thanks to the placeholders, VASP processes for each replica are placed in their own nodes. If there are no placeholders, then half of the 24 VASP processes with be placed next to the 12 initial processes in the first node, and the other half will be placed in the adjacent node (see figure below). This is more inefficient because internode communication is slower than intranode communication, and VASP would run slower with such fragmented placement of processes.
![Placement with placeholders](proc_place2.png)
