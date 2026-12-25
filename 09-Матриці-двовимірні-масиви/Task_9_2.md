rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    row = [int(x) for x in input().split()]
    matrix.append(row)

row_sums = []
col_sums = [0] * cols

for i in range(rows):
    current_row_sum = 0
    for j in range(cols):
        value = matrix[i][j]
        current_row_sum += value
        col_sums[j] += value
    row_sums.append(current_row_sum)

row_output = " ".join(str(x) for x in row_sums)
col_output = " ".join(str(x) for x in col_sums)

print(f"рядки: {row_output}")
print(f"стовпці: {col_output}")
