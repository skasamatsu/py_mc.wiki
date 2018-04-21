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
An example run for the 2D Ising model is given in examples/ising2D.py. (Hopefully it is self-explanatory after reading the following description of the basic setup.)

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

