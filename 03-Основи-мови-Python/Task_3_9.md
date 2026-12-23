import math

first, second = map(int, input().split())

gcd_val = math.gcd(first, second)
lcm_val = (first * second) // gcd_val

print(f"НСД = {gcd_val}, НСК = {lcm_val}")
