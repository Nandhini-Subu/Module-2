# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```

#
import math

n = int(input())

for i in range(n):
    print(" " * (n-i-1), end="")

    for j in range(i+1):
        x = math.factorial(i) // (math.factorial(j) * math.factorial(i-j))
        print(x, end=" ")

    print()
```
# Sample Output
<img width="876" height="437" alt="image" src="https://github.com/user-attachments/assets/7eeae986-55d2-49dd-9d63-4256bde4484c" />

## Result
Thus the python program is executed successfully.
