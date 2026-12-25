s = input()

best_char = ""
best_cnt = 0

for ch in s:
    if ch == " ":
        continue
    cnt = s.count(ch)
    if cnt > best_cnt:
        best_cnt = cnt
        best_char = ch

print(f"'{best_char}', {best_cnt} разів")
