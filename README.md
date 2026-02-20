🧾 Expense Tracker (Java)

A simple command-line Expense Tracker written in Java to help you log, view, categorize, and summarize your expenses.

📌 This project allows users to:

➕ Add new expenses with date and category

👀 View all expenses

🗂 Re-categorize expenses

📊 Calculate the total amount spent

📋 View a summary report by category

🔧 Features

✔ Add new expense records
✔ View all logged expenses
✔ Change category of an expense
✔ Calculate total expenses
✔ Display summary of total spending by category

📁 Project Structure
📦 ExpensesTracker
 ┣ 📄 Main.java
 ┣ 📄 calculateExpense.java
▶ How It Works

Running the program presents a menu:

Expense Tracker
_____________________________
0. Exit Program
1. Add Expense
2. View Expense
3. Categorize Expense
4. Calculate Expense
5. View Summary Report

Users can select options to perform the respective actions interactively.

🚀 Getting Started
🧾 Prerequisites

You need to have:

✔ Java JDK installed (version 8 or above)
✔ Command line / terminal access

📌 Run Locally

Clone the Repo

git clone https://github.com/shivrajcodez/ExpensesTracker.git

Navigate to the Project

cd ExpensesTracker

Compile the Java files

javac Main.java calculateExpense.java

Run the Application

java Main
🧠 How It Works (Short Overview)

You are prompted to enter an expense amount, date, and category.

Each expense is stored in an in-memory list.

The app maintains a category-wise total so you can see how much you spent per category.

(All data is lost once the program exits, as persistence isn’t implemented.)

💡 Example Usage
Enter Amount: 150.0
Date (YYYY-MM-DD): 2026-02-20
Enter Category: Food

1. Amount: Rs.150.00 Date: 2026-02-20 Category: Food


📌 Notes

✔ This project is a great starting point for learning Java basics like classes, collections, and I/O.
✔ It can be extended with file persistence, GUI, or database support.

🧑‍💻 Contributing

Feel free to fork, improve this project (like adding file storage or a GUI), and submit a pull request.
