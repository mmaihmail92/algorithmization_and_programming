principal, rate = map(float, input().split())

amount = principal * (1 + rate / 100) ** 3

print(f"{amount:.2f}")
