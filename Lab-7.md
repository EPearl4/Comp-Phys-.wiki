# Goals 
In this lab called Numerical Integration, we used a trapezoid integration method to measure the area under a curve. We then compared this to an implemented Python integration to measure the difference in calculations. This is very similar to the rectangle method but with trapezoids, the area is more accurate.  

# OverView 
##  PreLab
We worked through a worksheet that gave us an understanding of how the trapezoid integration will calculate the area under a curve. 
* First we found the area of a trapezoid which is Hight*1/2(base+Top) 
* With that we were able to take a function that creates a half circle on a graph and compute the area under the half circle by breaking the graph into even increments. Using the function 1/2(y1+y2)+(x2-x1)
* We then increased the number of increments and compared that with the previous calculation to prove that the increase of increments gives a more precise answer. 
## Trap function 
W now had to create the trapezoid function using ideas from the Prelab. This function had to take in X and Y values then return the integral under a curve which I called Area.
``` Python 
def trap(x,y):
  Area = 0
  for i in range(1,len(x)):
    Area += 1/2*(y[i]+y[i-1])*(x[i]-x[i-1])
  return Area
```
## Calculate area Under half circle function 
The area of a circle is r= sqrt(x^2+y^2). To make this a half-circle you simply multiply by 1/2.
Using that I create a function that will plug in x and r values to that equation which returns the y value. 
``` Python 
def mycircle(x,r=2):

  y = np.sqrt(r**2-x**2)
  return y
```
## Using my circle function in the integration function
Using the numpy application "linspace" I create a range of values that would be my xmin and xmax to the semicircle. Using the mycicle function I can create y values to plug into the trap function.
```Python 
x_vals= np.linspace(-2,2,100)

y = mycircle(x_vals)

Area_circle= trap(x_vals,y)

print(f'The Area unerneath the curve is {Area_circle:.5f}')
```
## Acuraccy 
Using the common percent error function I compared the expected value(correct value) to the measured value I calculated 
```Python 
Actual = (1/2)*(np.pi)*(2**2)

percent_error= (abs(Actual-Area_circle))/(Actual)*100

print(f'The Percent Error is {percent_error:.4f}')
```
Then to prove that the increase of x increments will create a more exact answer in the linspace function we made the steps 1000 and then plugged that value into the percent error function. 

## Integral of the Gaussian Distribution
In this section, we used the Gaussian function to create a set of points on a graph 
$f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$
```Python 
sigma = 1
mean= 0
x = np.linspace(-sigma,sigma,100)
def myguass(x,mean,sigma):
  fx = 1/(np.sqrt(2*np.pi)*sigma)*np.exp((-1/2)*((x-mean)/sigma)**2)
  return fx
```
I then used a link that showed us the correct value for the Gaussian distribution based on the range of numbers I used. Using the percent error equation I was able to see how accurate the calculation was. After that, I increased the range of numbers and then compared it with the expected value and It showed a trend that the greater the range of increments the more accurate the measurement.  

Finally, I used the Python built-in functions to compare my measured values with the Python values. 

## Monte Carlo 
Using the Monte Carlo method we measured the Area under the circle and created a plot to represent what the Monte Carlo method looks like. 
The Monte Carlo method uses randomness to calculate problems and with the increase of sampling the increase of accuracy. 
``` Python 
def mcintegrate(radius = 1, num = 1000, visualize = False):

  xpt = np.random.uniform(-radius, radius, num)
  ypt = np.random.uniform(0, radius, num)

  ptBelow = ypt <= mycircle(xpt,radius)
  ptAbove = ypt > mycircle(xpt,radius)

  areaCircle = np.sum(ptBelow) / num * (2 * radius ** 2)

  if visualize == True:
    plt.figure(figsize=(8, 8))
    x = np.linspace(-radius, radius, 100)
    plt.plot(x, mycircle(x), 'k-', label='Half Circle')
    plt.scatter(xpt[ptBelow], ypt[ptBelow], color='blue', label='Points Below')
    plt.scatter(xpt[ptAbove], ypt[ptAbove], color='red', label='Points Above')

  return areaCircle
```
```Python 
xVal = np.linspace(-2,2,10000000)

yVal = mycircle(xVal)

areaVal = trap(xVal,yVal)

areaValMonte = mcintegrate(2, visualize = True)

print(f"This is my calculated area value using my trap function, {areaVal}")

print(f"This is my calculated area value using my mcintegrate function, {areaValMonte}")
```

# Figures 
Monte Carlo 
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/51efeefc-4c4e-4460-ad35-d3e12cb3d535)
Pre-Lab Numerical Integration 
![](file:///C:/Users/emmet/Downloads/CamScanner%2004-04-2024%2018.00.pdf)
![](file:///C:/Users/emmet/Downloads/CamScanner%2004-04-2024%2018.00.pdf)