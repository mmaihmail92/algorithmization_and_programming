s = input()
k = int(input())

res = ""

for ch in s:
    if "a" <= ch <= "z":
        base = ord("a")
        shift = (ord(ch) - base + k) % 26
        res += chr(base + shift)
    elif "A" <= ch <= "Z":
        base = ord("A")
        shift = (ord(ch) - base + k) % 26
        res += chr(base + shift)
    else:
        res += ch

print(f'"{res}"')
