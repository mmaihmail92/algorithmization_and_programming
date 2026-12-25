n = int(input())

if n < 1 or n > 12:
    res = "помилка"
elif n == 12 or n == 1 or n == 2:
    res = "зима"
elif n >= 3 and n <= 5:
    res = "весна"
elif n >= 6 and n <= 8:
    res = "літо"
else:
    res = "осінь"

print(res)
