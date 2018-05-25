### How to set up your Monte Carlo simulation
Let's now look inside `ising2D.py`. Near the top, we import some standard packages, as well as parts of the py_mc package distributed here.
```python
import numpy as np
import random as rand
import sys
from py_mc.mc import model, CanonicalMonteCarlo, binning, observer_base
```

Now, to perform a Metropolis Monte Carlo simulation using py_mc, the user has to define 3 classes that we will call _configuration_, _model_, and _observer_. 

Configurations for the 2D Ising model can be defined using the number of spins in _x_ and _y_ directions, and a 2D numpy array of shape (_x_,_y_). Thus, we define a _configuration_ class called `ising2D_config` that can be initialized using (_x_, _y_). Let's also supply a `prepare_random` method to prepare an initial configuration randomly, as well as a `__str__` method for printing out the current configuration to the terminal.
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
Next, we define a _model_ class that has to have at least these three methods: 
* `energy(self, configuration)`-- calculate the energy from the _configuration_
* `trialstep(self, configuration, energy)` -- define how to perform a Metropolis trial step, and return the configuration change _dconfig_ to be used by `newconfig()`, as well as the energy change _dE_ which will be used to determine if the trial step is accepted or not.
* `newconfig(self, configuration, dconfig)` -- define how to construct the new _configuration_ from _dconfig_ after the trial step is accepted

Since it would be nice if we could easily switch from a ferromagnetic to an antiferromagnetic Ising model, we assign its _J_ value upon initialization. We also add a `magnetization()` method for calculating the total magnetization from a given `ising2D_config`.
```python
class ising2D(model):
    # It isn't really necessary to inherit "model" here
    '''This class defines the 2D ising model'''

    model_name = "ising2D"

    def __init__(self, J):
        self.J = J

    def energy(self,ising2D_config):
        ''' Calculate total energy of the 2D Ising model'''
        e = 0.0
        config = ising2D_config.config # config should be 2D numpy array
        for i in range(ising2D_config.lenX):
            for j in range(ising2D_config.lenY):
                e += self.J*config[i,j]*(config[i-1,j] + config[i,j-1])
        return e

    def magnetization(self,ising2D_config):
        '''Calculate magnetization'''
        return ising2D_config.config.sum()

    def trialstep(self, ising2D_config, energy):
        # energy is just a placeholder and isn't used
        # here
        # choose x,y randomly
        x = rand.randrange(ising2D_config.lenX)
        y = rand.randrange(ising2D_config.lenY)
        # Position of flipped spin to be used by newconfig():
        dconfig = [x,y]
        config = ising2D_config.config

        # Calculate energy change if spin flips at x,y
        x1 = x + 1
        if x == ising2D_config.lenX - 1:
            x1 = 0
        y1 = y + 1
        if y == ising2D_config.lenY - 1:
            y1 = 0
        dE = -2.0*self.J*config[x,y]*(config[x-1,y] + config[x1, y] ¥
         + config[x, y-1] + config[x, y1])
        #print dconfig, dE
        return dconfig, dE

    def newconfig(self, ising2D_config, dconfig):
        '''Construct the new configuration after the trial step is accepted'''
        ising2D_config.config[dconfig[0],dconfig[1]] *= -1
        return ising2D_config
```
If you don't need to do any sampling during the Monte Carlo run, then you're now set to run the calculation. You have to create an instance of `ising_2D` and `ising_2D_config` and use them to initialize the Monte Carlo calculator.
```python
config = ising2D_config(10,10)
config.prepare_random()
model = ising2D(J=-1)
calc = CanonicalMonteCarlo(model=model, kT=3.0, config=config)
calc.run(100000)
```
After this run, `config` should contain the spin configuration after 100,000 Metropolis trial steps at _T_ = 3.0/_J_.

On the other hand, in order to sample physical properties, you have to define an _observer_ class that defines the physical quantities to be measured during the simulation. Sampling is performed when you provide an _observer_ instance as an argument to `calc.run()`.

```python
class observer(observer_base):
    # Inheriting observer_base is necessary for correct operation
    def __init__(self):
        self.energy_obs = []
        self.magnet_obs = []
    def logfunc(self, calc_state):
        energy = calc_state.energy
        magnetization = calc_state.model.magnetization(calc_state.config)
        absmag = abs(magnetization)
        # Save observations at each step for binning analysis
        self.energy_obs.append(energy)
        self.magnet_obs.append(absmag)
        return energy, absmag
```
```python
sample_frequency = 1 #we sample every step
#the frequency for printing observer.logfunc() to obs.dat; 
# set to large value since printing is slow
print_frequency = 100000000 
myobserver = observer()
obs = calc.run(mcsteps,sample_frequency, # Run sampling steps
                       print_frequency,myobserver)
```
Upon completion of the run, `obs` is a list containing the averages of `myobserver.logfunc()`.

We put this all together to calculate the temperature dependence of the energy and absolute magnetization of the Ising model. To avoid getting stuck in local minima, we start from high temperature and work downwards.
```python
if __name__ == "__main__":
    J = -1.0
    kT = abs(J) * 5.0
    size = 10
    nspin = size*size
    nstep_param = 16
    eqsteps = 2**nstep_param*10 #equilibration steps
    mcsteps = 2**nstep_param*40 #measurement steps
    sample_frequency = 1 #we sample every step
    print_frequency = 100000000 #the frequency for printing observer.logfunc() to obs.dat

    binlevel = int(np.log2(mcsteps//30))
    config = ising2D_config(size,size)
    config.prepare_random()
    model = ising2D(J)
    binning_fileE = open("binningE.dat", "w")
    binning_fileM = open("binningM.dat","w")
    for kT in np.linspace(5.0, 0.01, 10):
        kT = abs(J)*kT
        calc = CanonicalMonteCarlo(model, kT, config)
        calc.run(eqsteps) # run equilibration steps

        myobserver = observer() # provide a new observer instance
        obs = calc.run(mcsteps,sample_frequency, # Run sampling steps
                       print_frequency,myobserver)

        # binning analysis for putting error bars on data
        error_estimateE = binning(np.asarray(myobserver.energy_obs)/nspin,binlevel)
        error_estimateM = binning(np.asarray(myobserver.magnet_obs)/nspin,binlevel)
        binning_fileE.write("\n".join([str(x) for x in error_estimateE])+"\n\n\n")
        binning_fileM.write("\n".join([str(x) for x in error_estimateM])+"\n\n\n")
        print(kT,"\t", "\t".join([str(x/nspin) for x in obs]), np.max(error_estimateE), np.max(error_estimateM))
        sys.stdout.flush()
```