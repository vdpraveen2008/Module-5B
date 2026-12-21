# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
~~~
import pandas as pd
student_data1 = {
    'name': ['Anastasia', 'Dima'],
    'score': [12.5, 9.0]
}
student_data2 = {
    'name': ['Katherine', 'James'],
    'score': [16.5, 8.0]
}
df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)
df = pd.concat([df1, df2], axis=0)
print(df)
~~~
## Output
<img width="344" height="134" alt="747771075-95a45064-739f-4c89-b5e1-1efbe313125a" src="https://github.com/user-attachments/assets/539ee3a1-0f02-4df1-8afe-d711fdcf4cab" />

## Result
Thus, the Python program was executed successfully to join two Pandas DataFrames row-wise using pd.concat() with axis=0.
