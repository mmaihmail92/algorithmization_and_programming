n = int(input())

cnt = 0
even = 0

while n > 0:
    d = n % 10
    cnt += 1
    if d % 2 == 0:
        even += 1
    n //= 10

print(f"цифр = {cnt}, парних = {even}")
