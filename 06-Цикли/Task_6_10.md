n = int(input())

s = 0

for i in range(1, n):
    if n % i == 0:
        s += i

res = "досконале" if s == n else "не досконале"
print(res)
