first = [int(x) for x in input().split()]
second = [int(x) for x in input().split()]

merged = first + second

for i in range(len(merged)):
    for j in range(len(merged) - 1 - i):
        if merged[j] > merged[j + 1]:
            merged[j], merged[j + 1] = merged[j + 1], merged[j]

print(merged)
