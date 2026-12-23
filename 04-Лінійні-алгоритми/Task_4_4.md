n = int(input())

hundreds = n // 100
tens = (n // 10) % 10
units = n % 10

result = units * 100 + tens * 10 + hundreds

print(result)
