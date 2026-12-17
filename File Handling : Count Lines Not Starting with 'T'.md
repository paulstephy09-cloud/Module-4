# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
file = open("story.txt", "r")

# Initialize counter
count = 0

# Iterate through each line
for line in file:
    # Check if the first character is not 'T'
    if not line.startswith('T'):
        count += 1

# Close the file
file.close()

# Print the result
print("Number of lines that do not start with 'T':", count)

## Output

## Result
