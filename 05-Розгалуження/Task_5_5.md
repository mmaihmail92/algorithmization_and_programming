a, b, c = map(float, input().split())

if a <= 0 or b <= 0 or c <= 0 or (a + b <= c) or (a + c <= b) or (b + c <= a):
    res = "не трикутник"
elif a == b == c:
    res = "рівносторонній"
elif a == b or a == c or b == c:
    res = "рівнобедрений"
else:
    res = "різносторонній"

print(res)
