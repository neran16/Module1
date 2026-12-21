# 1 Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```
a=int(input("Enter a number:"))
if a%2==0:
   print("EVEN")
else:
   print("ODD")
```

## Output
<img width="332" height="227" alt="Screenshot 2026-12-20 184531" src="https://github.com/user-attachments/assets/60cc4b47-326d-471a-b1c6-a245b673a211" />



## Result
The program to check whether the given number is **even** or **odd** using `if...else` statements has been successfully executed and verified.


# 2 Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
```
a = (0 == True)
b = (False == False)
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

## Output
<img width="256" height="168" alt="Screenshot 2026-12-21 094357" src="https://github.com/user-attachments/assets/fc52d8b1-3aa9-4be3-a9ff-a36885defa79" />

## Result
Thus, the Python program to evaluate and print the results of boolean and arithmetic expressions involving True and False was successfully executed and verified.

# 3 Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
```
print('T')
print('a')
```

## Output
<img width="130" height="132" alt="Screenshot 2026-12-21 095035" src="https://github.com/user-attachments/assets/c75160cb-6dd6-4cdb-bb7f-7ee5d9b2e225" />


## Result
Thus, the Python program to print the characters 'T' and 'a' using character literals was successfully executed and verified

# 4 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

## Output
<img width="435" height="167" alt="Screenshot 2026-12-21 095313" src="https://github.com/user-attachments/assets/b4cc8e6b-ef52-4791-9b5e-1a35feb4e89f" />


## Result
Thus, the Python program to read two integers, create a complex number using complex(a, b), and print the complex number along with its real (x.real) and imaginary (x.imag) parts was successfully executed and verified.

# 5 Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
```
men_stepped_on_the_moon = input("Enter a string: ")
print(men_stepped_on_the_moon)
```

## Output
<img width="698" height="62" alt="Screenshot 2026-12-21 100142" src="https://github.com/user-attachments/assets/8796fb2c-1158-4f44-a91e-4336185db00f" />


## Result
Thus, the Python program to read a string from the user using input() into the variable men_stepped_on_the_moon and print it was successfully executed and verified.
