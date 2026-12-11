# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:

Step 1: 
Import the NumPy library.

Step 2: 
Create a matrix using `np.array()` with the given elements.

Step 3: 
Use the `np.linalg.matrix_rank()` function to calculate the rank of the given matrix.

Step 4:
Display the calculated rank using the `print()` statement.


~~~python
#Program to find the rank of a matrix.
#Developed by: Tharun S
#RegisterNumber: 212225240174

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[1,2,3],[3,6,9]])
solution=np.linalg.matrix_rank(a)
print(solution)
~~~

## Output:

<img width="696" height="354" alt="image" src="https://github.com/user-attachments/assets/e90ee168-96ba-4c15-9083-1171e8fd3bee" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

