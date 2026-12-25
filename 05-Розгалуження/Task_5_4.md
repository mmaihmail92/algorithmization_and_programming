x, y = map(float, input().split())

if x == 0 and y == 0:
    res = "початок"
elif x == 0:
    res = "на осі OY"
elif y == 0:
    res = "на осі OX"
elif x > 0 and y > 0:
    res = "I"
elif x < 0 and y > 0:
    res = "II"
elif x < 0 and y < 0:
    res = "III"
else:
    res = "IV"

print(res)
