rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

rotated = []
for i in range(rows):
    new_row = []
    for j in range(cols):
        new_row.append(matrix[rows - 1 - j][i])
    rotated.append(new_row)

for i in range(rows):
    for j in range(cols):
        print(f"{rotated[i][j]:4d}", end="")
    print()
