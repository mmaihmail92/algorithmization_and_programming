s = input()
ch = input()

cnt = 0
indices = []

for i in range(len(s)):
    if s[i] == ch:
        cnt += 1
        indices.append(str(i))

print(f"{cnt} разів, індекси {' '.join(indices)}")
