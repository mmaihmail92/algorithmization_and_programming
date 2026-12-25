nums = [int(x) for x in input().split()]

total = 0
prod = 1
n = 0

for x in nums:
    total += x
    prod *= x
    n += 1

avg = total / n if n > 0 else 0.0
print(f"сума {total}, добуток {prod}, n={n}, середнє {avg:.2f}")
