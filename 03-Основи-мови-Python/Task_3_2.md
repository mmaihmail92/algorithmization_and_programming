total_seconds = int(input())

hours = total_seconds // 3600
remaining = total_seconds % 3600
minutes = remaining // 60
seconds = remaining % 60

print(f"{hours}:{minutes:02d}:{seconds:02d}")
