nums = [int(x) for x in input().split()]

unique_nums = []

for x in nums:
    already_seen = False
    for seen in unique_nums:
        if seen == x:
            already_seen = True
            break
    if not already_seen:
        unique_nums.append(x)

print(unique_nums)
