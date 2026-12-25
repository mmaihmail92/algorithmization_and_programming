rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

above_sum = 0
below_sum = 0

for i in range(rows):
    for j in range(cols):
        if j > i:
            above_sum += matrix[i][j]
        elif j < i:
            below_sum += matrix[i][j]

print(f"вище = {above_sum}, нижче = {below_sum}")
