# Numpy

```py
import numpy as np

python_list = [1, 2, 3, 4, 5] # Python List: [1, 2, 3, 4, 5], <class 'list'>
numpy_array = np.array([1,2,3,4,5,6]); # Numpy Array: [1 2 3 4 5], <class 'numpy.ndarray'>, x35 times faster
numpy_array_2d = np.array([[1,2,3],[4,5,6]]); # Numpy Array: [[1 2 3] [4 5 6]]
numpy_array_d = np.array([[1,2,3], [4,5,6]], ndmin=3); # Numpy Array: [[[1 2 3] [4 5 6]]]
np.array([1,2,3], dtype=np.int32) # Numpy Array with specified data type: [1 2 3]

np.zeros(3) # [0. 0. 0.]
np.zeros((2,3)) # [[0. 0. 0.] [0. 0. 0.]]

np.ndim(numpy_array) # 1 (number of dimensions)
np.shape(numpy_array) # (6,)
numpy_array.shape = (2,3) #[[1 2 3] [4 5 6]]
numpy_array.reshape(3,2) # [[1 2] [3 4] [5 6]] (reshape to 3x2 array)

np.ones(3) # [1. 1. 1.]
np.ones((2,3)) # [[1. 1. 1.] [1. 1. 1.]]
np.eye(3) # Identity matrix: [[1. 0. 0.] [0. 1. 0.] [0. 0. 1.]]
np.empty(3) # [0. 0. 0.] (uninitialized values)

np.linspace(2, 10, 5) # From 2 to 10, 5 evenly spaced numbers: [ 2.   4.   6.   8.  10.]

np.random.seed(0) # Seed for reproducibility
np.random.rand(3,2) # Random numbers between 0 and 1 in a 3x2 array: [[0.5488135  0.71518937] [0.60276338 0.54488318] [0.4236548  0.64589411]]
a = np.random.randint(1, 10, size=(3, 3)) # [[6 1 4] [4 8 4] [6 3 5]]Random integers between 1 and 10 in a 3x3 array
a[0] # [6 1 4] (first row)
a[0:2] # [[6 1 4]] (first row as a 2D array)
a[-1] # [6 3 5] (last row) / Last element of the array

np.sum(a) # 41 (sum of all elements)
np.prod(a) # 103680 (product of all elements)
np.mean(a) # 4.555555555555555 (mean of all elements)
np.max(a) # 8 (maximum value)
np.min(a) # 1 (minimum value)
np.std(a) # 2.309401076758503 (standard deviation)
np.var(a) # 5.333333333333333 (variance)
np.argmin(a) # 1 (index of the minimum value)
np.argmax(a) # 4 (index of the maximum value)

np.concatenate((a, a)) # Concatenate two arrays: [[6 1 4] [4 8 4] [6 3 5] [6 1 4] [4 8 4] [6 3 5]]
np.array_split(a, 3) # Split array into 3 equal parts: [array([[6, 1, 4]]), array([[4, 8, 4]]), array([[6, 3, 5]])]

a.astype(np.float32) / np.astype(a, np.float32) # Convert array to float32: [[6. 1. 4.] [4. 8. 4.] [6. 3. 5.]]

numpy_array[0:2] # Slicing: [1 2] # not include last index element
numpy_array[:2] # Slicing: [1 2] # starting from the beginning
numpy_array[2:] # Slicing: [3 4 5] # starting from index 2 to the end
numpy_array[1:5:2] # Slicing: [2 4] # from index 1 to 5 with step 2
numpy_array[::-1] # Slicing: [5 4 3 2 1] # reverse the array
numpy_array[0][2] # Accessing element: 3 (first row, third column)

array1 + array2 # Element-wise addition
np.add(array1, array2) # Element-wise addition using numpy function
array1 - array2 # Element-wise subtraction
np.subtract(array1, array2) # Element-wise subtraction using numpy function
array1 * array2 # Element-wise multiplication
np.multiply(array1, array2) # Element-wise multiplication using numpy function
array1 / array2 # Element-wise division
np.divide(array1, array2) # Element-wise division using numpy function
np.dot(array1, array2) # Dot product of two arrays

numpy_array.copy() # Create a copy of the array, Create new array
numpy_array.view() # Create a view of the array, Bind to older array, changes in one will affect the other
```
