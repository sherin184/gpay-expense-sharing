# 💸 Expense Splitter using Python

## 📌 Description

This project is a simple **expense sharing and settlement system** built using Python.
It helps a group of friends track shared expenses and calculates who owes money and who should receive it.

The program automatically splits expenses and suggests the **minimum number of transactions** required to settle all debts.

## 🚀 Features

* Add expenses with multiple beneficiaries
* Automatically splits amount equally
* Calculates net balance for each person
* Suggests optimized transactions
* Displays results in a clean table format using PrettyTable

## 🛠️ Technologies Used

* Python
* NumPy
* PrettyTable

## 📦 Installation

Run the following command to install required libraries:
pip install numpy prettytable

## ▶️ How to Run
1. Save the code in a file (e.g., `expense_splitter.py`)
2. Run the file:

python expense_splitter.py
## 👥 Example Friends

* Alice
* Bob
* Carol
* David

## 📊 Example Output
The program will display:

* Who should pay whom
* Final balance summary in table format

## 💡 How It Works
* Uses a **matrix** to store expenses
* Calculates:
  * Total paid
  * Total owed
  * Net balance
* Matches debtors with creditors to minimize transactions
## 🔮 Future Improvements

* Add user input instead of hardcoded values
* Create a GUI
