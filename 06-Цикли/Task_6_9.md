n = int(input())

cnt = 0
primes = []

for x in range(2, n + 1):
    is_prime = True
    i = 2
    while i * i <= x:
        if x % i == 0:
            is_prime = False
            break
        i += 1
    if is_prime:
        primes.append(str(x))
        cnt += 1

print(f"{' '.join(primes)} ({cnt} чисел)")
