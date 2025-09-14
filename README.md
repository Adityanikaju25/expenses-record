# expenses-record


import csv
from datetime import datetime

FILE = "expenses.csv"

def add_expense(item, amount):
    with open(FILE, "a", newline="") as f:
        writer = csv.writer(f)
        writer.writerow([datetime.now().strftime("%Y-%m-%d"), item, amount])
    print(f"Added: {item} - ₹{amount}")

def view_expenses():
    total = 0
    print("\n--- Your Expenses ---")
    with open(FILE, "r") as f:
        reader = csv.reader(f)
        for row in reader:
            date, item, amount = row
            total += float(amount)
            print(f"{date}: {item} - ₹{amount}")
    print(f"\nTotal Spent: ₹{total}")

if __name__ == "__main__":
    while True:
        print("\n1. Add Expense  2. View Expenses  3. Exit")
        choice = input("Choose: ")
        if choice == "1":
            item = input("Item: ")
            amount = input("Amount: ")
            add_expense(item, amount)
        elif choice == "2":
            view_expenses()
        else:
            break
