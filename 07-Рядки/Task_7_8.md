s = input()

words = s.split()
titled_words = []
abbr = ""

for w in words:
    titled = w[0].upper() + w[1:]
    titled_words.append(titled)
    abbr += w[0].upper()

print(f'"{" ".join(titled_words)}", {abbr}')
