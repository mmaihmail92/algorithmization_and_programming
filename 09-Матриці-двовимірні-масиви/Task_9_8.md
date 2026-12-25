rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

row_sums = []
for i in range(rows):
    total = 0
    for j in range(cols):
        total += matrix[i][j]
    row_sums.append(total)

for i in range(rows):
    for j in range(rows - 1 - i):
        if row_sums[j] > row_sums[j + 1]:
            row_sums[j], row_sums[j + 1] = row_sums[j + 1], row_sums[j]
            matrix[j], matrix[j + 1] = matrix[j + 1], matrix[j]

for i in range(rows):
    for j in range(cols):
        print(f"{matrix[i][j]:4d}", end="")
    print()
