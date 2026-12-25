w_str, cls = input().split()
w = float(w_str)

if cls == "econom":
    limit = 20
elif cls == "business":
    limit = 30
else:
    limit = None

if limit is None:
    res = "невідомий клас"
elif w <= limit:
    res = 0
else:
    over = w - limit
    res = over * 15

print(res if isinstance(res, str) else f"{res:g}")
