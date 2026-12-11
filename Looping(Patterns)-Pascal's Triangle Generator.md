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
import math

# Input the number of rows from the user
rows = int(input("Enter the number of rows: "))

# Loop from 0 to the number of rows
for n in range(rows):
    # Print leading spaces to shape the triangle
    print(" " * (rows - n - 1), end="")
    
    # Compute and print values for each column in the current row
    for k in range(n + 1):
        # Compute C(n, k) = n! / (k! * (n - k)!)
        value = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(value, end=" ")
        
    # Move to the next line after completing a row
    print()
```

## Sample Output
```
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1
```

## Result
Thus a Python program has been created that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

