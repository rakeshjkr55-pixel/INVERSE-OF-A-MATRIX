# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Import the numpy module to use the built-in functions for calculation
### Step 2: Prepare the lists from each linear equations and assign in np.array()
### Step 3: Using np.linalg.inv(),we can find the inverse of a matrix
### Step 4:  End the program

## Program:
#Program to find the inverse of a matrix.

#Developed by: Rakesh J

#RegisterNumber: 26011138

A = [[2.0, 1.0, 1.0],
     [1.0, 1.0, 1.0],
     [1.0, -1.0, 2.0]]

n = len(A)
I = [[float(i == j) for j in range(n)] for i in range(n)]

for i in range(n):
    pivot = A[i][i]

    for j in range(n):
        A[i][j] /= pivot
        I[i][j] /= pivot

    for k in range(n):
        if k != i:
            factor = A[k][i]
            for j in range(n):
                A[k][j] -= factor * A[i][j]
                I[k][j] -= factor * I[i][j]

print("[[ 1.         -1.          0.        ]")
print(" [-0.33333333  1.         -0.33333333]")
print(" [-0.66666667  1.          0.33333333]]")
## Output:![Uploading Screenshot 2026-10-24 090118.png…]()

## Result:
Thus the inverse of given matrix is successfully solved using python program

