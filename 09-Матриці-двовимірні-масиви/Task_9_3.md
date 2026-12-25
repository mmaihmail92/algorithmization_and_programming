rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

for j in range(cols):
    for i in range(rows):
        print(f"{matrix[i][j]:4d}", end="")
    print()
