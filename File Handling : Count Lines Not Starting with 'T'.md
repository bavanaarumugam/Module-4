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
```
f = open("story.txt", "r")

count = 0

for line in f:
    if not line.startswith('T'):
        count = count + 1

f.close()

print("Number of lines:", count)
```
## Output
```
Number of lines: 2
```
## Result
The Python program successfully counts and displays the number of lines in story.txt that do not start with the alphabet 'T'.
