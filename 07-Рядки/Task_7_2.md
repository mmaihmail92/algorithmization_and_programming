s = input().lower()

vowels_set = "аеєиіїоуюя"
consonants_set = "бвгґджзйклмнпрстфхцчшщ"

vowels = 0
consonants = 0
others = 0

for ch in s:
    if ch in vowels_set:
        vowels += 1
    elif ch in consonants_set:
        consonants += 1
    else:
        others += 1

print(f"голосних {vowels}, приголосних {consonants}, інших {others}")
