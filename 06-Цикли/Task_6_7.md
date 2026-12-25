n = int(input())

a, b = 0, 1
s = 0
seq = []

for _ in range(n):
    seq.append(str(a))
    s += a
    a, b = b, a + b

print(f"{' '.join(seq)}, сума = {s}")
