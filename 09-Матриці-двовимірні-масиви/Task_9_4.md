rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

main_diag_sum = 0
sec_diag_sum = 0

for i in range(rows):
    main_diag_sum += matrix[i][i]
    sec_diag_sum += matrix[i][rows - 1 - i]

print(f"головна = {main_diag_sum}, побічна = {sec_diag_sum}")
