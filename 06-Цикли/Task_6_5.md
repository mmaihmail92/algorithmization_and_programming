n = int(input())

cnt = 0
divs = []

for i in range(1, n + 1):
    if n % i == 0:
        divs.append(str(i))
        cnt += 1

print(f"{' '.join(divs)} ({cnt} дільників)")
