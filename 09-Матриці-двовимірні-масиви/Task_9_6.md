rows, cols = [int(x) for x in input().split()]

matrix = []
for _ in range(rows):
    matrix.append([int(x) for x in input().split()])

positive_count = 0
negative_count = 0
zero_count = 0

for i in range(rows):
    for j in range(cols):
        value = matrix[i][j]
        if value > 0:
            positive_count += 1
        elif value < 0:
            negative_count += 1
        else:
            zero_count += 1

print(f"додатних {positive_count}, від'ємних {negative_count}, нулів {zero_count}")
