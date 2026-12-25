s = input()

res = ""
cnt = 0

for ch in s:
    if ch.isdigit():
        res += "#"
        cnt += 1
    else:
        res += ch

print(f'"{res}", замін {cnt}')
