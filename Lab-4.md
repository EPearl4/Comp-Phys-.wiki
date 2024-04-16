# Goals 
In this lab, the goal is to use the Euler Method to display the trajectory of a cannonball projectile. Using the Euler method we are able to estimate what the trajectory would look like by manipulating the amount of time steps. The problem is very similar to Gen Physics 1 projectile motion problem but with the addition of Air resistance which is given to us. 

# Overview 
## Warm-Up 
The problem was to write a function that would return our course grade based on the percentages of each category weight percentage. In the function called GPA, I input a list of grades and the weight of the category. I created the arrays of grades and weights and then called the function. Then a simple formatted print statement to return the grade average. 
```Python 
# your function here
def gpa(grades, weight):
  cat_grade = grades*weight

  course_grade = 0

  for i in cat_grade:
    course_grade += i
  return course_grade

# create a list of grades
gradelist = np.array([84,88,91,96,99])
# create the list of weights
weights = np.array([.35,.15,.2,.1,.2])
# Feed the following array into your function
grades = gpa(gradelist,weights)
# print out your course grade
# use a formatted print statement to print two decimal places
print(f'This is the grade,{grades:.2f}')

```
## Constants + Initial Conditions 
Started off with naming constants and initial conditions like mass, radius, gravity, launch angle, initial position, and, dt. 

## Air Resistance 
In this lab, we introduced air resistance which is labeled as $B_2$. We are claiming that the coefficient of Air resistance is .5 although we know that when a certain velocity is reached there is change. We are given $F_d=CρAv^2=B_2V^2$

## Acceleration functions
Then I created a function called accel_vert that used an if statement depending on velocity being less than 0. This function takes in mass, velocity and drag.
```Python 
def accel_vert (vy,B2,m):
  g= 9.8

  if vy < 0:
    ay = -g + (B2/m)*vy**2
  else:
    ay= -g - (B2/m)*vy**2

  return ay
```
Following that I created a function called accel_horizontal that tracks the acceleration in the x direction. This function takes in all the same variables but in the function, gravity is not used because there is no gravity in the x direction.
```Python
def accel_horizontal(vx,B2,m):
  ax = -(B2/m)*vx**2

  return ax
```
## Calculate Function 
Now the calculate function, we have all our initial values and then use a while loop to involve the Euler method depending on the interval value. I used the append command to add the Euler Method values to the initial values. The point on the interval is to take the previous value and then add that to the new value which will give us a changing value throughput the trajectory.

```Python 

def calculate(x0,y0,v0x,v0y,dt,B2,m):
  vx = [v0x]
  vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]

  i=1

  while y[i-1]>= 0:

    t.append(t[i-1]+dt)
    y.append(y[i-1]+vy[i-1]*dt)
    x.append(x[i-1]+vx[i-1]*dt)
    vx.append(vx[i-1]+accel_horizontal(vx[i-1],B2,m)*dt)
    vy.append(vy[i-1]+ accel_vert(vy[i-1],B2,m)*dt)

    i= i + 1

  return vx,vy,x,y,t
```
## Plotting results 
I called the function and then used subplot to plot 4 different graphs that showed the X position vs. time, Y position vs. Time, X velocity vs. Time, Y velocity.
```Python 
plt.subplot(2,2,1)
plt.plot(t,x,'r-',label='X Position(m) vs. Time (s)')
plt.legend ()
plt.xlabel('Time(s)')
plt.ylabel('X Position(m)')

plt.subplot(2,2,2)
plt.plot(t,y,'g-',label='Y Position(m) vs.Time(s)')
plt.legend ()
plt.xlabel('Time(s)')
plt.ylabel('Y Position')

plt.subplot(2,2,3)
plt.plot(t,v_x,'k-',label='Velocity_x(m/s) vs.Time(s)')
plt.legend ()
plt.xlabel('Time(s)')
plt.ylabel('Velocity_x')

plt.subplot(2,2,4)
plt.plot(t,v_y,'b-',label='Velocity_y(m/s) vs.Time(s)')
plt.legend ()
plt.xlabel('Time(s)')
plt.ylabel('Velocity_y')
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/1f7ea924-b31e-406d-8375-2dc0a8c6fee4)
### Different Launch Angles 
Now I created a range of launch angles from 15-90 degrees and also loop to run through the new values. 
```Python 
theta0_deg = np.arange(15,90,15)

plt.figure()
for theta in theta0_deg:
  theta_1 = np.radians(theta)

  v0x= v0*np.cos(theta_1)
  v0y = v0*np.sin(theta_1)
  v_x,v_y,x,y,t = calculate(x0,y0,v0x,v0y,dt,myB2,m)

  plt.plot(x,y)
  plt.xlabel('x position(m)')
  plt.ylabel('y position(m)')
```
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/3554ac6a-6fc5-4081-83d6-64b1f3e2046a)



 