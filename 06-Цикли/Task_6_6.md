n = int(input())

if n <= 1:
    res = "ні просте, ні складене"
else:
    is_prime = True
    i = 2
    while i * i <= n:
        if n % i == 0:
            is_prime = False
            break
        i += 1
    res = "просте" if is_prime else "складене"

print(res)
