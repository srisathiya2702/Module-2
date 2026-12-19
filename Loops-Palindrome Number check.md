## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

<img width="508" height="488" alt="Screenshot 2026-12-19 211231" src="https://github.com/user-attachments/assets/3e0378f1-2003-4f5f-ad97-517c67d225cb" />

## Output

<img width="155" height="122" alt="Screenshot 2026-12-19 211238" src="https://github.com/user-attachments/assets/99f09058-7f19-408c-9ce3-0bcc49c44fde" />

## Result
Thus, the Python program to check whether the given number is a palindrome using a while loop was executed successfully.
