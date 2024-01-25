# Goal
The goal of this notebook is to help you review some of the basics of Python.
# Overview 


* We read through the code and edited the mistakes
* Used text boxes to type kinematic equations(referenced past material) used latex to type the equations 
* Reviewed lists and how to print lists, also used append statements to add to lists 
* Used "for" and "while" loops 
* Did some challenging conditional statements to detect errors in code 
* Reviewed basic functions 
* Did some plotting which position, velocity and acceleration of an object 
## Functions 
This is an example of one of the basic functions we did turning feet into miles 
```
def feet2miles(feet):
  return feet/5280




# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
This code is for three separate plots that show the position, velocity, and acceleration of a ball thrown 
```
import numpy as np
from matplotlib import pyplot as plt
s0 = 50 
v0 = 15 
a = -9.8 
t = np.linspace(0,5,100)
def height(t):
  return s0 +v0 * t +.5 *a *t**2 
def velocity(t):
  return v0 + a *t 
def acceleration(t):
  return a*np.ones(len(t))

y = height(t)
x = velocity(t)
z = acceleration(t)

plt.figure(figsize=(6,10))


plt.subplot(3,1,1)
plt.plot(t,y)
plt.xlabel("Time")
plt.ylabel("Height")
#plt.title("Position Vs. Time")


plt.subplot(3,1,2)
plt.plot(t,x)
plt.xlabel("Time")
plt.ylabel("Velocity")
#plt.title("Velocity Vs. Time ")


plt.subplot(3,1,3)
plt.plot(t,z)
plt.xlabel("Time")
plt.ylabel("Acceleration")
#plt.title("Acceleration Vs. Time ")

```
## Graphs + Figures 
These three plots are from the ball being thrown 
![download](https://github.com/EPearl4/Comp-Phys-/assets/156846573/6326d960-3715-45bf-bc17-c9219e666acb)
![download (1)](https://github.com/EPearl4/Comp-Phys-/assets/156846573/66eb4669-386c-4190-9dd0-b2d9780d426b)
![download (2)](https://github.com/EPearl4/Comp-Phys-/assets/156846573/f46c8f35-b8b9-4322-afd6-0695a18c7c47)
