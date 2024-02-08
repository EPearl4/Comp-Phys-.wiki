# Goals 
The goal of this lab is to use the Euler method to model systems that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.
# Tools 
We used the numPy library and pyplot from the Matplotlib library for functions and graphing purposes
```
import numpy as np
from matplotlib import pyplot as plt
```
# Overview 
## The first step was to write a function that set up the time and number arrays 
In this, we used "int" to make nsteps an integer of the value from tmax/dt. nsteps is then used in time and number of surviving nuclei which are returned 
```
def initialize (N0,tau,tmax,dt):
  nsteps=int(tmax/dt)
  t= np.zeros(nsteps)
  n_nuclei= np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
```
## The next step was creating a function that put Eulers method into use 
To do this we created a function that would loop over the array of nuclei. We used a for statement to do this and for time we used a "len" for the length of time
```
def calcualte (t,n_nuclei,dt,tau):
  for i in range(1,len(t)):
    t[i] = t[i-1] + dt
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
  return t, n_nuclei
```
# Functions 
# Graphs + Figures 