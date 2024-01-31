# Goal 

The goal of this lab is to introduce the basic plotting and visualization functions that we will use throughout the semester.
# Tools 

The main tool that we will use for plotting functions and data is Matplotlib
# OverView 

* Started off with warm-up functions using the Modulo Operator which shows if we have a remainder 
* Created an OddEven function which takes in a number and gives a response depending on whether it is odd or even 
* Learned how to read in data using "!wget" and how to pull data out by columns. 
* Created 2 graphs from the data we pulled out based on the Magnitude and Temperature of the stars
* We also learned how to pull in photos and graph them ourselves 
* We fit a straight line to data from the data collected by Rober Millikan in the Photo Electric effect experiment he composed 
* Used different kids of plots like histograms, sub plots and, 3D plots 


## Functions 
This is the OddEven function where it takes in a number and give a response
```
def oddeven(integer):
  try:
    if isinstance(integer, int):
      if integer % 2 == 0:
        print("even steven")
      else:
        print("thats odd...")
  except Exception as e:
    print("An error has occured",e)
```
This is how I read in the data from the stars 
```
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
```
This is how I added a photo from my computer to a graph 
```
from google.colab import files
upload = files.upload()
```
This is the code from the SubPlots I created that used Sin, Cos, Tan and all of them against theta
```
theta = np.linspace(0,2*np.pi,100)
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta),'b')
plt.title("Sin(theta) vs. Theta", fontsize=10)
plt.xlabel("Theta",fontsize=10)
plt.ylabel("Sin(theta)", fontsize=10)


plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta),'r')
plt.title("Cos(theta) vs. Theta", fontsize=10)
plt.xlabel("Theta",fontsize=10)
plt.ylabel("Cos(theta)", fontsize=10)


plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta),'g')
plt.title("Tan(theta) vs. Theta", fontsize=10)
plt.xlabel("Theta",fontsize=10)
plt.ylabel("Tan(theta)", fontsize=10)

plt.subplot(2,2,4)
plt.plot(theta,np.sin(theta),'b')
plt.plot(theta,np.cos(theta),'r')
plt.plot(theta,np.tan(theta),'g')
plt.title("All Three fucntions", fontsize=10)
plt.xlabel("Theta",fontsize=10)

```
## Graphs + Figures
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/82632861-e440-4dee-a8c3-64970205e4d0)
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/e2611084-718e-4a90-ac02-b0fcec09b7d6)
![image](https://github.com/EPearl4/Comp-Phys-/assets/156846573/2de2c235-9bdc-4b51-8f34-868d567c44ba)
