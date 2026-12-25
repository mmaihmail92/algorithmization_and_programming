s = input().lower()

clean = ""
for ch in s:
    if ch.isalnum():
        clean += ch

res = "так" if clean == clean[::-1] else "ні"
print(res)
