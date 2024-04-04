# Goals 
In this lab called Numerical Integration, we used a trapezoid integration method to measure the area under a curve. We then compared this to an implemented Python integration to measure the difference in calculations. This is very similar to the rectangle method but with trapezoids, the area is more accurate.  

# OverView 
## In PreLab we worked through a worksheet that gave us an understanding of how the trapezoid integration will calculate the area under a curve. 
* First we found the area of a trapezoid which is Hight*1/2(base+Top) 
* With that we were able to take a function that creates a half circle on a graph and compute the area under the half circle by breaking the graph into even increments. Using the function 1/2(y1+y2)+(x2-x1)
* We then increased the number of increments and compared that with the previous calculation to prove that the increase of increments gives a more precise answer. 
## Trap function 
To create the trap function we used the previous equation in the prelab. This function had to take in an X and Y values then return the integral under a curve which I called Area
``` Python 
def trap(x,y):
  Area = 0
  for i in range(1,len(x)):
    Area += 1/2*(y[i]+y[i-1])*(x[i]-x[i-1])
  return Area
```
# Figures 