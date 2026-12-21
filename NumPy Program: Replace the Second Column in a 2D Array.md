# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
~~~
import numpy as np
a = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])
new_col = np.array([10, 20, 30])
b = np.delete(a, 1, axis=1)
c = np.insert(b, 1, new_col, axis=1)
print(c)
~~~

## Output
<img width="261" height="94" alt="747760427-0b6fde62-b660-4f01-a002-8bbb056dbd3b" src="https://github.com/user-attachments/assets/bdf35f67-91a5-4595-84e3-ab40b6bf6b7b" />

## Result
Thus, the Python program was executed successfully to delete the second column and insert a new column at the same position using NumPy functions np.delete() and np.insert().
