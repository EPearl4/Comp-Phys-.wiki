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
We then called the code and gave initial values 

# Graphs + Figures 
## After running our code we made plots of the Nuclei serving over time and compared it to the Analyitc solution 
```
# plot the number of nuclei versus time using black squares
figure = plt.figure()
plt.plot(calc[0],calc[1], marker ='s', color='k')
plt.title('Surviving Nuclei 0ver time')
plt.xlabel('time')
plt.ylabel('nuclei')
# plot the analytic solution using a solid black line
tline=np.linspace(0,tmax,100)
yline=N0*np.exp(-tline/tau)
plt.figure()
plt.plot(tline,yline,'k-')
plt.title('analytic solution')
plt.xlabel('time')
plt.ylabel('nuclei')
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/e82be4d4-322e-46a1-a620-0ae80279917a)
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/7d7540f8-75e4-4485-8a59-bd471a9a9299)
