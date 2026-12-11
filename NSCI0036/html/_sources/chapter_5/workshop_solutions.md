---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.18.1
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

# Workshop 5: Solutions

+++

## Exercise 1

The 2-moving average of `x` is formed by averaging the 2 values on either side of `x_i` (5 values in total). We can modify the for loop we just saw. The index of `x` should be extended by 1 on either side - from `i-2` to `i+3`. The for loop also needs to change, otherwise when `i=1` or `i=n-1` the subarray `x[i-2:i+3]` will go outside the bounds of `x`.

```{code-cell} python
import numpy as np

x = np.array([1.0, 5.0, 3.4, 2.1, 6.5, 2.4, 3.1])
n = len(x)

y = np.zeros(n)

for i in range(2, n - 2):
    y[i] = np.average(x[i-2:i+3])
    
print("2-moving average:", y)
```

## Exercise 2

We need to adapt our code so that it will work for an integer `k`. Notice that to adapt the code above from the 1-moving average to the 2-moving average, we just needed to change the range of the for loop and adjust the index of $x$ so we don't go out of bounds. 

The first element of the array that has `k` elements before it will be at index `k`. The last element to have `k` elements after it will be at index `n-k-1`, so we adjust the for loop to cover `range(k, n-k)` (remembering that it won't include the last element). 
Then to get the subarray containing the `k` elements before and after the index `i`, we can use `x[i-k:i+k+1]`. The function looks like:

```{code-cell} python
def moving_average(x, k):
    n = len(x)
    y = np.zeros(n)

    for i in range(k, n - k):
        y[i] = np.average(x[i-k:i+k+1])

    return y
```

We can check it works by calling:
```{code-cell} python
print(moving_average(x, 1))
print(moving_average(x, 2))
```

## Exercise 3

To adapt our function we need to change the for loop to cover the full range from `0` to `n`, and then replace the lower limit with `max(i-k, 0)` and the upper limit with `min(i+k+1, n)`. 

```{code-cell} python
def moving_average(x, k):
    n = len(x)
    y = np.zeros(n)

    for i in range(0, n):
        y[i] = np.average(x[max(i-k, 0):min(i+k+1, n)])

    return y
```
Let's check this works:

```{code-cell} python
print(moving_average(x, 2))
```

## Exercise 4

First we need to calculate the moving averages
```{code-cell} python
pressure_data = [1018.3, 1018.3, 1015.7, 1014.3, 1011.8, 1011.4, 1015.5, 1016.0, 1016.9, 1016.8, 1016.4, 1017.5, 1018.8, 1018.1, 1017.1, 1018.4, 1022.0, 1022.8, 1021.8, 1020.5, 1021.0, 1019.8, 1018.9, 1018.4, 1017.8, 1018.1, 1019.6, 1017.4, 1015.8, 1015.5, 1017.5, 1018.9, 1017.7, 1014.4, 1014.2, 1016.0, 1016.1, 1015.6, 1016.4, 1015.7, 1016.6, 1019.6, 1021.6, 1021.4, 1020.6, 1017.6, 1016.5, 1016.2, 1013.0, 1005.4, 1007.4, 1012.2, 1015.2, 1016.1, 1014.3, 1012.4, 1014.2, 1013.1, 1012.9, 1012.1, 1010.6, 1010.0, 1010.5, 1010.3, 1007.4, 1008.9, 1007.4, 1006.9, 1009.8, 1014.8, 1014.9, 1016.6, 1014.1, 1011.1, 1010.7, 1009.8, 1011.9, 1012.6, 1011.8, 1009.8, 1008.9, 1010.6, 1009.9, 1010.2, 1009.5, 1009.0, 1007.1, 1007.1, 1007.5, 1005.0, 1004.2, 1004.2, 1007.2, 1005.0, 1002.9, 1007.4, 1010.4, 1010.6, 1008.6, 1006.2, 1005.9, 1006.8, 1004.6, 1002.4, 1003.2, 1004.4, 1003.1, 1000.9, 998.6, 999.9, 1001.6, 1002.1, 1004.1]
# get the moving averages
moving_avg_5 = moving_average(pressure_data, 5)
moving_avg_10 = moving_average(pressure_data, 10)
```

Then we can build up the plot. Here we have used the `color` keyword to plot the underlying pressure data in black, and added labels and a legend so we can see which line is which.
```{code-cell} python
import matplotlib.pyplot as plt

# build the plot
plt.figure(figsize=(10,8))
plt.plot(pressure_data, label = "raw data", color = "black")
plt.plot(moving_avg_10, label = "10 day")
plt.plot(moving_avg_5, label = "5 day")
plt.xlabel("Day")
plt.ylabel("Pressure (mbar)")
plt.legend()
```

## Exercise 5

To find the 1-moving average of the cell at position `i, j` we need to take the average of all the cells in the rows `i-1` up to and including `i+1`, and in the columns `j-1` up to and including `j+1`. Remember we need to add 1 to the final index to make sure we get the whole 3-by-3 array. 

```{code-cell} python
x = np.array([[0, 0, 0, 0, 0],
              [0, 6, 6, 6, 0],
              [0, 6, 6, 6, 0],
              [0, 6, 6, 6, 0],
              [0, 0, 0, 0, 0]])

y = np.zeros((5, 5))

for i in range(1, 4):
    for j in range(1, 4):
        sub_array = x[(i-1):(i+2), (j-1):(j+2)]
        y[i, j] = np.average(sub_array)
        
print(y)
```

## Exercise 6

First we can load the image and retrieve the shape of the array - this will tell us what size our new array should be. 
```{code-cell} python
x = np.loadtxt("falling_cat.txt")
n, m = x.shape
y = np.zeros((n, m))
```

Then we just need to adapt out code to work for an array of this shape. The inside of the nested for loop can stay the same, but we need to change the upper limit of both loops. When there were five rows and five columns the upper limit was four, so now we should use `n-1` and `m-1`.
```{code-cell} python
for i in range(1, n-1):
    for j in range(1, m-1):
        sub_array = x[(i-1):(i+2), (j-1):(j+2)]
        y[i, j] = np.average(sub_array)
        
plt.imshow(x, cmap="gray")
plt.imshow(y, cmap="gray")
```

## Exercise 7

Let's write a function that calculates the k-moving average of the 2d array `x`. We need to adjust the limits of the for loops and the indices of the sub-array - just like we did in 1 dimension! We will leave the zero padding so the for loops should go from row `k` to `n-k-1` and from column `k` to `m-k-1`. The sub-array should contain the `2k+1` by `2k+1` array centred at `i, j`, which goes from row `i-k` to `i+k` and from column `j-k` to `j+k`. Remember to add 1 to the upper limits!

```{code-cell} python
def moving_average_2d(x, k):
    # get the shape
    n, m = x.shape
    
    # set up the empty array
    y = np.zeros((n, m))
    
    # fill in moving avg
    for i in range(k, n-k):
        for j in range(k, m-k):
            sub_array = x[(i-k):(i+k+1), (j-k):(j+k+1)]
            y[i, j] = np.average(sub_array)
           
    return y
```

Testing this we see that as we make `k` bigger, the image gets blurrier.

```{code-cell} python
x = np.loadtxt("falling_cat.txt")
plt.figure()
plt.imshow(x, cmap="gray")


# this should result in a very blurry image
y = moving_average_2d(x, 8)
plt.figure()
plt.imshow(y, cmap="gray")
```

## Exercise 8

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

def downsample_1d(x_input):
    n = len(x_input)
    m = n // 2 # using // instead of / ensures that m is a whole number
    x_output = np.zeros(m)
    
    for i in range(m):
        x_output[i] = (x_input[2*i] + x_input[2*i+1]) / 2

    return x_output

x = np.array([2, 9, 8, 1, 6, 6, 5, 2])

y = downsample_1d(x) 
print(y) # should print [5.5 4.5 6.  3.5]
```

## Exercise 9

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

def downsample_2d(x_input):
    n1, n2 = np.shape(x_input)
    m1 = n1 // 2 # using // instead of / ensures that m is a whole number
    m2 = n2 // 2
    x_output = np.zeros((m1, m2))

    # Your code here:
    #
    # Loop over all elements of x_output.
    # for each element, set it to the average
    # of the appropriate 2 x 2 subarray of x_input
    
    return x_output

x = np.array([[1, 2, 3, 4],
              [2, 4, 6, 8],
              [3, 6, 9, 12],
              [4, 8, 12, 16]])

y = downsample_2d(x) 
print(y) # should print [[2.25  5.25]
         #               [5.25 12.25]]
```

## Exercise 10

```{code-cell} python
def downsample_by_factor(x_input, f):
    n1, n2 = np.shape(x_input)
    m1 = n1 // f # using // instead of / ensures that m is a whole number
    m2 = n2 // f
    x_output = np.zeros((m1, m2))
    
    for i in range(m1):
        for j in range(m2):
            x_output[i,j] = np.mean(x_input[f*i:f*i+f,f*j:f*j+f])
    
    return x_output

data = np.array([[ 0,  4,  1, -4, -2,  3,  3, -2, -4,  1,  4,  0],
                 [ 3,  8,  5,  0,  1,  7,  7,  1,  0,  5,  8,  3],
                 [ 4,  9,  6,  0,  2,  8,  8,  2,  0,  6,  9,  4],
                 [ 2,  7,  4, -1,  0,  6,  6,  0, -1,  4,  7,  2],
                 [-1,  3,  0, -5, -3,  2,  2, -3, -5,  0,  3, -1],
                 [-4,  0, -2, -8, -7,  0,  0, -7, -8, -2,  0, -4],
                 [-4,  0, -3, -9, -7,  0,  0, -7, -9, -3,  0, -4],
                 [-2,  2,  0, -6, -4,  1,  1, -4, -6,  0,  2, -2],
                 [ 2,  6,  3, -2,  0,  5,  5,  0, -2,  3,  6,  2],
                 [ 4,  9,  6,  0,  2,  8,  8,  2,  0,  6,  9,  4],
                 [ 4,  9,  5,  0,  1,  8,  8,  1,  0,  5,  9,  4],
                 [ 1,  5,  2, -3, -1,  4,  4, -1, -3,  2,  5,  1],
                 [-2,  2, -1, -7, -5,  0,  0, -5, -7, -1,  2, -2],
                 [-4,  0, -3, -9, -7, -1, -1, -7, -9, -3,  0, -4],
                 [-3,  1, -2, -8, -6,  0,  0, -6, -8, -2,  1, -3]])

print(downsample_by_factor(data, 5))
```

## Exercise 11
```{code-cell} python
def upsample_by_factor(x_input, f):
    n1, n2 = np.shape(x_input)
    m1 = n1 * f # using // instead of / ensures that m is a whole number
    m2 = n2 * f
    x_output = np.zeros((m1, m2))
    
    for i in range(n1):
        for j in range(n2):
            x_output[i*f:i*f+f,j*f:j*f+f] = x_input[i,j]
    
    return x_output

print(upsample_by_factor(data, 3))
```
