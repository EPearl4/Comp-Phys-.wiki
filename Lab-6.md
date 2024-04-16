# Goals 
The goal of this lab is to create models that represent planetary motion around a fixed star/sun. With the use of the Euler method and the Euler-Cromer method, we can create a picture and compare differences. 
## Pre Lab 
Before lab, we had a discussion about the movement of planets and the forces that go into that. A few big distinctions that we made is that time will be measured in years due to how long it takes these massive objects to move around other massive objects. Our distance will be measured in Astronomical Units (AU) which is the distance from Earth to the sun. Our sun will also be in a stationary position although it does have an orbit to it. 
# Overview 
##  Initialize Function 
The first step to creating the code was to create the initial values that we would build off of later in the code. We need position, velocity, tmax, and time steps.Using np.zeros from the numpy library we are able to create new time arrays for each element where the value is zero. This lets us build off of the element with the amount of timesteps we are using. So now we have position,velocity and time arrays. 
```Python 
def initialize (x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps,'f')
  x = np.zeros(nsteps,'f')
  y = np.zeros(nsteps,'f')
  vx = np.zeros(nsteps,'f')
  vy = np.zeros(nsteps,'f')
  x[0] = x0
  y[0] = y0
  vx[0] = v0x
  vy[0] = v0y
  return t, x, y, vx, vy
```
## Distance Function 
We not created a distance function for the distance between the sun an the earth through its orbit using x and y values. Throughout the lab the orbit path changes so we cannot have a set number for the distance between the sun and the earth. Later in the lab there will be examples of how the distance between the sun and earth change. 
```Python 
def distance(x,y):
  r = np.sqrt(x**2 + y**2)
  return r
```
## Calcualte Function 
The calculate function takes in the initial values we created and an optional argument to use the Euler or Euler-Cromer method. To do that I used and if statement for the Euler-Cromer method inside of a for loop that runs through each value. This function will give us the position velocity and time arrays we will use to plot the images and graphs. 
```Python 
def calculate(t,x,y,vx,vy,dt, cromer = True):
  for i in range(1,len(vx)):
    Rse = distance(x[i-1],y[i-1])
    vx[i]= vx[i-1]-((4*np.pi**2)/(Rse**3))*x[i-1]*dt
    vy[i]= vy[i-1]-((4*np.pi**2)/(Rse**3))*y[i-1]*dt
    t[i]= t[i-1]+dt
    if cromer == True:
      x[i]= x[i-1]+vx[i]*dt
      y[i]= y[i-1]+vy[i]*dt
    elif cromer == False:
      x[i]= x[i-1]+vx[i-1]*dt
      y[i]= y[i-1]+vy[i-1]*dt
  return t, x, y, vx,vy
```
## Make plots function 
This function sets up what values we will be plotting with each other and changes on what values are being put into them. I used a subplot to make them organized in one collum. The first plot is a scatter of y vs x in and colored the points using the time array. The second plot is x, y, and the radius (r = np.sqrt(x**2+y**2)) vs time. The third plot is vx, vy, and the magnitude of the total velocity (v = np.sqrt(vx**2+vy**2)) vs time .
```Python 
def make_plots (t,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=t,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,2)
  r =np.sqrt(x**2+y**2)
  plt.plot(t,x,label = 'X Position Vs. Time ')
  plt.plot(t,y, label = 'Y Position Vs. Time')
  plt.plot(t,r, label = 'Radius Vs. Time')
  plt.xlabel('Time')
  plt.ylabel('Position')
  plt.legend()

  plt.subplot(1,3,3)
  v = np.sqrt(vx**2+vy**2)
  plt.plot(t,vx,label= 'X Velocity Vs. Time')
  plt.plot(t,vy, label = 'Y Velocity Vs. Time')
  plt.plot(t,v, label = 'Velocity Vs. Time')
  plt.xlabel('Time')
  plt.ylabel('Velocity')
  plt.legend()
```
## Main Function 
The main function calls all the functions with the correct values,
```Python 
def main(x0,y0,v0x,v0y,tmax,dt, cromer = True):
  tArray, xArray, yArray, vxArray, vyArray= initialize(x0,y0,v0x,v0y,tmax,dt)

  t, x, y, vx,vy = calculate(tArray, xArray, yArray, vxArray, vyArray, dt, cromer= cromer)

  make_plots(t,x,y,vx,vy)

  return t,x,y,vx,vy
```
# Plots 
This first plot is the main function with these Initial values. Notice how the orbit stays a perfect circle and the velocity stays steady
```Python 
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = .001# time step in years
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/a00859a0-9d37-4477-965b-b2993639930f)
For this plot, we changed the Initial velocity to see how that would affect the plot. The initial values changed are below. You can see how the velocity changes and how the orbit starts to get affected. 
```Python 
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 1 # initial x velocity in AU/yr
v0y = 1+(2*np.pi)   # initial y velocity in AU/yr
tmax = 10 # time in years
dt = .1 # time step in years
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/212d8c5e-0ae1-4363-9954-39b61f83d95d)
In this plot, all the conditions are the same except the initial velocity is now -1. The Orbit is no longer constant and is falling out of its regular path. The Distance between the Earth and the sun starts be increase as time passes. The Velocity of the earth revolving around the sun starts to fluctuate. There are times when it is moving faster and slower than normal. The Orbit starts to look random and even chaotic. The distance between the earth and the sun changes and doesn't look to have a pattern to it. Similarly with increasing the initial value the velocity is no longer at a constant rate but now it fluctuates an even greater amount. As the distance is changed from the earth to the sun the velocity that the earth moves starts to have an oscillating pattern. I wouldn't say that either of these models is an elliptical orbit. Maybe the first more than the second but there is no real oval-shaped orbit that would define a elliptical path. Yes, when the distance between the sun and earth is smaller the velocity of the earth is substantially faster. You can see this in the graphs where the blue and orange lines dip down when the radius line is increased.
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/a08b4ffe-cc10-4c05-bec7-4283e76f3bf5)
For this next plot I used the Euler Method Instead of the Euler-Cromer Method. You can see how the orbit is unstable and velocity is also unstable. 
```Python 
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01# time step in years
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/20068d89-3d9a-4c37-b6fb-cf7681243b9a)
This last plot I used mars instead of earth. To do this I had to alternate some of the code which is shown below. 
```Python
def make_plots (t,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=t,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,2)
  r =np.zeros(len(np.sqrt(x**2+y**2)))+1.52
  plt.plot(t,x,label = 'X Position Vs. Time ')
  plt.plot(t,y, label = 'Y Position Vs. Time')
  plt.plot(t,r, label = 'Radius Vs. Time')
  plt.xlabel('Time')
  plt.ylabel('Position')
  plt.legend()

  plt.subplot(1,3,3)
  v = np.sqrt(vx**2+vy**2)
  plt.plot(t,vx,label= 'X Velocity Vs. Time')
  plt.plot(t,vy, label = 'Y Velocity Vs. Time')
  plt.plot(t,v, label = 'Velocity Vs. Time')
  plt.xlabel('Time')
  plt.ylabel('Velocity')
  plt.legend()

def main(x0,y0,v0x,v0y,tmax,dt, cromer = True):
  tArray, xArray, yArray, vxArray, vyArray= initialize(x0,y0,v0x,v0y,tmax,dt)

  t, x, y, vx,vy = calculate(tArray, xArray, yArray, vxArray, vyArray, dt, cromer= cromer)

  make_plots(t,x,y,vx,vy)

  return t,x,y,vx,vy
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/c2cc4eec-2f9a-4aef-9f81-0d04d3985fa0)
