nums = [int(x) for x in input().split()]

reversed_nums = []

for i in range(len(nums) - 1, -1, -1):
    reversed_nums.append(nums[i])

print(reversed_nums)
