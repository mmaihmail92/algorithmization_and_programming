minutes, price_per_min, vat_rate = map(float, input().split())

subtotal = minutes * price_per_min
vat_amount = subtotal * (vat_rate / 100)
total = subtotal + vat_amount

print(f"без ПДВ: {subtotal:6.2f}")
print(f"ПДВ:     {vat_amount:6.2f}")
print(f"разом:   {total:6.2f}")
