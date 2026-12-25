age_str, gender = input().split()
age = int(age_str)

if age < 0 or (gender != "ч" and gender != "ж"):
    res = "помилка"
elif age < 18:
    res = "так"
elif gender == "ж" and age >= 60:
    res = "так"
elif gender == "ч" and age >= 65:
    res = "так"
else:
    res = "ні"

print(res)
