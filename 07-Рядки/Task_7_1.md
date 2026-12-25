s = input()

length = len(s)
first = s[0]
last = s[-1]
rev = s[::-1]

print(f"{length}, '{first}', '{last}', \"{rev}\"")
