n = int(input())

d1 = n // 10
d2 = n % 10
rev = d2 * 10 + d1
s = n + rev

print(f"{rev}, сума = {s}")
