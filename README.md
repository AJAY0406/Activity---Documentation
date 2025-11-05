#  OOP Calculator in Python

##  Program Overview
This program is a simple calculator built using Object-Oriented Programming (OOP) principles in Python. It allows users to input two numbers and select an arithmetic operation (`+`, `-`, `*`, `/`). The calculator then performs the selected operation and displays the result. It also handles errors such as division by zero and invalid inputs.

##  Development Environment
- **Programming Language**: Python 3.11+
- **IDE**: Visual Studio Code
- **Tools Used**:
  - Python extension for VS Code
  - Terminal for running the script
  - Optional: Git for version control

##  Implementation Process
1. **Class Creation**: Defined a `Calculator` class with methods for each arithmetic operation (`add`, `subtract`, `multiply`, `divide`).
2. **Input Handling**: Used `input()` to get two numbers and the desired operation from the user.
3. **Validation**:
   - Converted inputs to `float` using `float()`.
   - Checked for division by zero in the `divide()` method.
   - Used `if-elif` statements to match the operation symbol.
4. **Output**: Printed the result of the operation using `print()`.

##  Testing & Debugging

###  Sample Test Run 1
![Test Run 1](image.png)

###  Sample Test Run 2
![Test Run 2](image.png)

###  Bugs Encountered
- **Issue**: Program crashed when non-numeric input was entered.
- **Fix**: Wrapped input parsing in a `try-except` block to catch `ValueError`.
