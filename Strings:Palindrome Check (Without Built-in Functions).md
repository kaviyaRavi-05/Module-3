# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```program
text = "google"
reversed_text = text[::-1]
if text == reversed_text:
    print(f'"{text}" is a palindrome.')
else:
    print(f'"{text}" is not a palindrome.')
```

## Output


<img width="667" height="452" alt="Screenshot 2026-12-17 170518" src="https://github.com/user-attachments/assets/7298f5fc-08bb-4224-aa81-66359a6c542b" />

## Result
The Python program successfully reverses the string "google" using slicing ([::-1]) and compares it with the original string to determine that it is not a palindrome
