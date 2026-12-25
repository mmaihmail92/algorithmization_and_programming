nums = [int(x) for x in input().split()]

original_id = id(nums)

left = 0
right = len(nums) - 1

while left < right:
    nums[left], nums[right] = nums[right], nums[left]
    left += 1
    right -= 1

print(nums)
print(f"id до: {original_id}, id після: {id(nums)}, той самий список: {original_id == id(nums)}")
