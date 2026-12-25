rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    row = [int(x) for x in input().split()]
    matrix.append(row)

total_sum = 0
max_val = matrix[0][0]
max_row = 0
max_col = 0

min_val = matrix[0][0]
min_row = 0
min_col = 0

for i in range(rows):
    for j in range(cols):
        current = matrix[i][j]
        total_sum += current

        if current > max_val:
            max_val = current
            max_row = i
            max_col = j

        if current < min_val:
            min_val = current
            min_row = i
            min_col = j

print(f"max={max_val} ({max_row},{max_col}), min={min_val} ({min_row},{min_col}), сума={total_sum}")
