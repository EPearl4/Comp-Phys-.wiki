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
```
def initialize (N0,tau,tmax,dt):
  nsteps=int(tmax/dt)
  t= np.zeros(nsteps)
  n_nuclei= np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
```
# Functions 
# Graphs + Figures 