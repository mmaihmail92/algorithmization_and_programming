n = int(input())

days = n // 1440
hours = (n % 1440) // 60
minutes = n % 60

print(f"{days} діб {hours} год {minutes} хв")
