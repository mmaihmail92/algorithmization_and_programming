nums = [int(x) for x in input().split()]

removed_count = 0

for i in range(len(nums) - 1, -1, -1):
    if nums[i] < 0:
        nums.pop(i)
        removed_count += 1

print(f"{nums}, видалено {removed_count}")
