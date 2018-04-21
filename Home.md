Welcome to the py_mc wiki!

## What this code is for
Under construction.

## Prerequisites
* python3
* numpy
* mpi4py (for parallel tempering)

## Installation
```
$ git clone https://github.com/skasamatsu/py_mc.git
$ export PYTHONPATH=$PWD/py_mc/py_mc:$PYTHONPATH
```

## Getting started with Metropolis Monte Carlo Simulation of the 2D Ising model
An example run for the 2D Ising model is given in examples/ising2D.py. It can be run as
```sh
$ python3 ising2D.py 2>&1 | tee output.log
```
It should take about 10 minutes to run on a modern PC (it's python, and I haven't seriously optimized the code performance, so it's not very fast, and is not meant to be fast). The result should be similar to
```
5.0      -0.427619842529        0.135195785522 0.00109036828326 0.000828391531239
4.44555555556    -0.491054428101        0.149993461609 0.00123795338643 0.00114681439385
3.89111111111    -0.57821736145 0.172269668579 0.00139894355832 0.00163690305418
3.33666666667    -0.703125061035        0.215418190002 0.00195815958784 0.00244576130489
2.78222222222    -0.938796203613        0.34749394989 0.00429294087167 0.00561296708221
2.22777777778    -1.52866859436 0.791217857361 0.00608795803509 0.0055334156195
1.67333333333    -1.9083927002  0.973404121399 0.00119845604816 0.000416538090361
1.11888888889    -1.9931050415  0.99821937561 0.000231406722733 6.1714305489e-05
0.564444444444   -1.99999490356 0.999998725891 5.09643554688e-06 1.27410888672e-06
0.01     -2.0   1.0 0.0 0.0
```
where the each column from left to right is the temperature, expectation value of the energy, expectation value of the absolute magnetization, the error for the energy, and the error for the absolute magnetization. The errors are estimated using binning analysis ([V. Ambegaokar M. Troyer, Amer. J. Phys. 78, 150 (2010)](https://dx.doi.org/10.1119/1.3247985)).

To set up a Monte Carlo simulation run using py_mc, the user has to define 3 classes: _model_, _configuration_, and _observer_. Configurations for the 2D Ising model can be defined using the number of spins in _x_ and _y_ directions, and a 2D numpy array of shape (_x_,_y_). Let's also supply a `prepare_random` method to prepare an initial configuration randomly.
```python
class ising2D_config:
    '''This class defines the 2D Ising model configuration'''

    def __init__(self, lenX, lenY):
        self.lenX = lenX
        self.lenY = lenY
        self.config = np.empty([lenX, lenY])

    def prepare_random(self):
        for i in range(self.lenX):
            for j in range(self.lenY):
                if rand.random() >= 0.5:
                    self.config[i,j] = 1
                else:
                    self.config[i,j] = -1

    def __str__(self):
        s = ""
        for i in range(self.lenX):
            for j in range(self.lenY):
                if self.config[i,j] < 0:
                    s += "-"
                else:
                    s += "+"
            s += "\n"
        return s
```

The _model_ class defines the calculation model and has to have three methods: 
* `energy(self, configuration)`-- calculate the energy from the _configuration_
* `trialstep(self, configuration, energy)` -- define how to perform a Metropolis trial step, and return the configuration change _dconfig_ to be used by `newconfig()`, as well as the energy change _dE_ which will be used to determine if the trial step is accepted or not.
* `newconfig(self, configuration, dconfig)` -- define how to construct the new _configuration_ from _dconfig_ after the trial step is accepted

```python
class ising2D_config:
    '''This class defines the 2D Ising model configuration'''

    def __init__(self, lenX, lenY):
        self.lenX = lenX
        self.lenY = lenY
        self.config = np.empty([lenX, lenY])

    def prepare_random(self):
        for i in range(self.lenX):
            for j in range(self.lenY):
                if rand.random() >= 0.5:
                    self.config[i,j] = 1
                else:
                    self.config[i,j] = -1

    def __str__(self):
        s = ""
        for i in range(self.lenX):
            for j in range(self.lenY):
                if self.config[i,j] < 0:
                    s += "-"
                else:
                    s += "+"
            s += "\n"
        return s
```

