Text Explanantion:
the statement: A1=A.copy(); only makes the copy of the outer list whose element is referencing to the same inner list.
hence, A and B are sharing the same inner list, so changing in B also changes A.
this can be fixed by copying each element of list or using deepcopy.

Correct code:
def abs_matrix_1(A):
    for i in range(len(A)):
        for j in range(len(A[0])):
            if A[i][j]<0:
                A[i][j] = -A[i][j]
    return A

def abs_matrix_2(A):
    A1 = [[ele for ele in row] for row in A]
    for i in range(len(A1)):
        for j in range(len(A1[0])):
            if A1[i][j]<0:
                A1[i][j] = -A1[i][j]
    return A1
    
A = [[0, 1], [2, 3], [4, 5]]

B = abs_matrix_2(A)
print(A[0][0])
B[0][0] = B[0][0] - 1
print(A[0][0])
