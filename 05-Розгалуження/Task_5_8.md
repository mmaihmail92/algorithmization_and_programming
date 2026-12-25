a, b, c = map(float, input().split())

if a == 0:
    if b == 0:
        if c == 0:
            res = "безліч розв'язків"
        else:
            res = "коренів немає"
    else:
        x = -c / b
        res = f"лінійне: x={x:g}"
else:
    d = b ** 2 - 4 * a * c
    if d > 0:
        x1 = (-b + d ** 0.5) / (2 * a)
        x2 = (-b - d ** 0.5) / (2 * a)
        res = f"x1={x1:g}, x2={x2:g}"
    elif d == 0:
        x = -b / (2 * a)
        res = f"x={x:g}"
    else:
        res = "коренів немає"

print(res)
