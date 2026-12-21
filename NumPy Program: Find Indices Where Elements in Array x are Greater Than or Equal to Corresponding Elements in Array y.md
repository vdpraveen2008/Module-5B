# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
~~~
import numpy as np
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 2, 1, 4, 3])
indices = np.where(x >= y)
print(indices[0])
~~~
## Output
<img width="179" height="39" alt="747759073-810d5aad-ef4e-41e3-a6b2-53bc204a670a (1)" src="https://github.com/user-attachments/assets/580e6609-36a1-41a6-b87f-bca9f3db58d3" />

## Result
Thus, the Python program was executed successfully to find the indices where elements of array x are greater than or equal to the corresponding elements of array y using np.where().
