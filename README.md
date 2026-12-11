# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1. Start the program.
2. Import the `os` module and set `os.environ["OPENBLAS_NUM_THREADS"] = "1"` to limit thread usage.
3. Import the `numpy` library as `np`.
4. Define the input 2D NumPy array `a` with the given matrix elements.
5. Compute the rank of the matrix using `np.linalg.matrix_rank(a)` and store it in `solution`.
6. Print the value of `solution`.
7. Stop the program.

## Program:
```
#Program to find the rank of a matrix.
#Developed by: Monika V
#RegisterNumber: 212225100028
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array( [[3,2,5],[1,1,2],[3,3,6]])
solution=np.linalg.matrix_rank(a)
print(solution)

```
## Output:
<img width="1043" height="677" alt="image" src="https://github.com/user-attachments/assets/9492510e-7414-4f51-8e27-f4882a1ecc50" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

