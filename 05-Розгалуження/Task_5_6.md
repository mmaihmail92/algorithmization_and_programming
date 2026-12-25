n = int(input())

if n < 0 or n > 100:
    res = "некоректний бал"
elif n >= 90:
    res = "A"
elif n >= 82:
    res = "B"
elif n >= 74:
    res = "C"
elif n >= 64:
    res = "D"
elif n >= 60:
    res = "E"
elif n >= 35:
    res = "FX"
else:
    res = "F"

print(res)
