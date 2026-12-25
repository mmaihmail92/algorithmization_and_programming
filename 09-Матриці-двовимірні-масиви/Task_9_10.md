m, k1 = [int(x) for x in input().split()]
a = []
for _ in range(m):
    a.append([int(x) for x in input().split()])

k2, n = [int(x) for x in input().split()]
b = []
for _ in range(k2):
    b.append([int(x) for x in input().split()])

if k1 != k2:
    print("Помилка: несумісні розміри матриць")
else:
    result = []
    for i in range(m):
        row = []
        for j in range(n):
            total = 0
            for t in range(k1):
                total += a[i][t] * b[t][j]
            row.append(total)
        result.append(row)

    for i in range(m):
        for j in range(n):
            print(f"{result[i][j]:4d}", end="")
        print()
