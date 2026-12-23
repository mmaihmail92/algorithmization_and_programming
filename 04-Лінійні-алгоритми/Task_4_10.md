n = int(input())

d = n // 10000
m = (n // 100) % 100
y = n % 100

print(f"{d:02d}.{m:02d}.20{y:02d}")
