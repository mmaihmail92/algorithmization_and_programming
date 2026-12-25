rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

r1, r2 = [int(x) for x in input().split()]
c1, c2 = [int(x) for x in input().split()]


for j in range(cols):
    temp = matrix[r1][j]
    matrix[r1][j] = matrix[r2][j]
    matrix[r2][j] = temp


for i in range(rows):
    temp = matrix[i][c1]
    matrix[i][c1] = matrix[i][c2]
    matrix[i][c2] = temp

for i in range(rows):
    for j in range(cols):
        print(f"{matrix[i][j]:4d}", end="")
    print()
