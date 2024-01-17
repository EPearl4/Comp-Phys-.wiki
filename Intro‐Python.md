-reviewed how to use NumPy 
-used different print statements 
- went over functions and how to return values from the function 
- refreshed on loops and different conditional statements 
- did basic plotting 
- made a function of our own using if and elif statements 


```python
def lucky7(test_value):
  if (test_value > 10): 
    print("This is greater than 10")
    return -99 
  elif  (test_value <1):
    print("This number is less than 1")
    return -99
  elif (test_value == 7):
    print("lucky guess")
    return 1 
  else:
    print("better luck next time")
    return 0
```