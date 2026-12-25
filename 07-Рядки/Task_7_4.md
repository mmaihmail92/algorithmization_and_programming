s = input().strip()

words = s.split()
cnt = 0
longest = ""

for w in words:
    cnt += 1
    if len(w) > len(longest):
        longest = w

print(f'{cnt} слова, найдовше "{longest}"')
