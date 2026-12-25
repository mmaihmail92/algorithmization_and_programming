nums = [int(x) for x in input().split()]

if nums:
    max_val = nums[0]
    max_idx = 0
    min_val = nums[0]
    min_idx = 0

    for i in range(1, len(nums)):
        if nums[i] > max_val:
            max_val = nums[i]
            max_idx = i
        if nums[i] < min_val:
            min_val = nums[i]
            min_idx = i

    print(f"max={max_val} (індекс {max_idx}), min={min_val} (індекс {min_idx})")
