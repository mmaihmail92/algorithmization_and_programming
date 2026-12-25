n = int(input())

mx = 0
mn = 9

while n > 0:
    d = n % 10
    if d > mx:
        mx = d
    if d < mn:
        mn = d
    n //= 10

print(f"max = {mx}, min = {mn}")
