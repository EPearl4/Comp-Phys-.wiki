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

# Part 3: Integral of the Gaussian Distribution

(10 points)

The gaussian function (aka normal distribution) is:
$$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $$

where:
* $\bar{x}$ is the average of a distribution
* $\sigma$ is the standard deviation of the distribution


Write a function **mygauss** that does the following:

* Input
  * x
  * mean
  * sigma

* calculate $f(x)$

* Return
  * $f(x)$



# Figures 