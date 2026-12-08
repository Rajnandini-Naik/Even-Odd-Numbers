# 🔢 Even or Odd Number Checker

A simple Python program that checks whether a number entered by the user is **Even or Odd** using conditional statements (`if-else`).

## 📌 Project Overview

This beginner-friendly Python project takes an integer as input from the user and determines whether it is even or odd using the modulo (`%`) operator.

## 🛠️ Technologies Used

- **Language:** Python
- **Concepts:** User Input, Conditional Statements (`if-else`), Modulo Operator (`%`)

## 💻 Code

```python
n = int(input("Enter the number: "))

if n % 2 == 0:
    print(n, "is even number.")
else:
    print(n, "is odd number.")
```

## ⚙️ How It Works

1. The program asks the user to enter a number.
2. It uses the modulo (`%`) operator to calculate the remainder when the number is divided by 2.
3. If the remainder is 0, the number is even.
4. Otherwise, the number is odd.

## ▶️ How to Run

1. Make sure Python is installed on your system.
2. Clone this repository:

   ```bash
   git clone <your-repository-link>
   ```

3. Navigate to the project folder:

   ```bash
   cd <project-folder>
   ```

4. Run the Python file:

   ```bash
   python even_odd.py
   ```

## 📸 Sample Output

**Example 1:**
```text
Enter the number: 10
10 is even number.
```

**Example 2:**
```text
Enter the number: 7
7 is odd number.
```

## 🎯 Learning Outcomes

- Understanding Python user input.
- Using `if-else` conditional statements.
- Learning the modulo (`%`) operator.
- Applying basic programming logic.

---

⭐ *A beginner Python project created to practice fundamental programming concepts.*