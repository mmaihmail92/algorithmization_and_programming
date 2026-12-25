nums = [int(x) for x in input().split()]

even_index_sum = 0
odd_index_sum = 0

for i in range(len(nums)):
    if i % 2 == 0:
        even_index_sum += nums[i]
    else:
        odd_index_sum += nums[i]

print(f"парні індекси {even_index_sum}, непарні {odd_index_sum}")
