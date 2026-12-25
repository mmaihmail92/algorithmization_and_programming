nums = [int(x) for x in input().split()]
k = int(input())

n = len(nums)

if n > 0:
    shift = k % n

    def reverse_range(arr, left, right):
        while left < right:
            arr[left], arr[right] = arr[right], arr[left]
            left += 1
            right -= 1

    reverse_range(nums, 0, shift - 1)
    reverse_range(nums, shift, n - 1)
    reverse_range(nums, 0, n - 1)

print(nums)
