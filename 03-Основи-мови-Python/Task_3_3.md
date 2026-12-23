num = int(input())

hundreds = num // 100
tens = (num // 10) % 10
units = num % 10

total = hundreds + tens + units

print(f"{hundreds} {tens} {units}, сума = {total}")
