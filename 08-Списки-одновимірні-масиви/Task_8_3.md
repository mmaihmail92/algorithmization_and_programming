nums = [int(x) for x in input().split()]

positive = 0
negative = 0
zeros = 0

for x in nums:
    if x > 0:
        positive += 1
    elif x < 0:
        negative += 1
    else:
        zeros += 1

print(f"додатних {positive}, від'ємних {negative}, нулів {zeros}")
