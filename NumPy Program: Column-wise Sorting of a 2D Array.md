# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
~~~
import numpy as np
a = np.array(eval(input()))
b = np.sort(a, axis=0)
print("Original Array:")
print(a)
print("Sorted Array:")
print(b)
~~~

## Output
<img width="296" height="225" alt="747757893-761fa1f1-6c02-49b6-b7c2-b24b1f726331 (1)" src="https://github.com/user-attachments/assets/8ea2673e-9e78-4c29-9822-84c080fef482" />

## Result
Thus, the Python program was executed successfully to sort each column of a 2D NumPy array in ascending order using np.sort() with axis=0.
