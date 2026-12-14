Bank Management System
A menu-driven Python application for practising object-oriented programming. Register customers, open savings and current accounts, transfer money, and review transaction history from the terminal.

All data stays in memory. Exiting the program clears customers, accounts, and transactions. Use sample data only.
Run the program
Save the Python source as bank.py. Open a terminal in the same folder and run the command below with Python 3.6 or later. No external packages are required.
python bank.py
If your system uses python3, run python3 bank.py. Enter a menu number and follow the prompts.
Try a savings account
Start a fresh session so the generated IDs match this example.
Menu choice	Enter when prompted	Expected result
1 — Register customer	Asha, then 1234567890	Customer ID CUST1
2 — Create account	CUST1, then savings, then 1000	Account number ACC1001
9 — Add interest	ACC1001	$45.00 in interest
5 — Check balance	ACC1001	$1,045.00
4 — Withdraw money	ACC1001, then 600	Withdrawal declined because only $445.00 would remain
12 — Exit	No further input	Session ends


Account rules
- Savings requires an opening deposit of at least $500. Withdrawals must leave at least $500. Each use of option 9 adds 4.5% of the current balance, so applying it twice compounds the interest.
- Current allows an overdraft of up to $1,000. A customer with $200 can withdraw up to $1,200.
Other menu options
Choice	Action
3	Deposit money into an account
6	Transfer funds between two accounts using their account numbers
7	View the account holder, balance, and account rules
8	Review an account's transaction history
10	Calculate the monthly loan instalment (EMI) and total repayment
11	List all accounts


For option 10, enter the principal, annual interest rate as a percentage, and duration in whole months. Use a positive rate and duration. The formula divides by zero if either is zero. Enter amounts as numbers without currency symbols or commas, since invalid numeric input can stop the program.
How the classes work together
- Account stores the balance and transaction history and provides deposit and withdrawal methods.
- SavingsAccount and CurrentAccount inherit from Account. Each overrides withdraw() to enforce its own rules.
- Customer links a customer's ID, name, and phone number to their accounts.
- Bank generates IDs, looks up records, and coordinates transfers. Its static method calculate_loan_emi() works without opening an account.
A transfer demonstrates polymorphism. The bank calls the sending account's withdraw() method, and the account type determines which withdrawal rule applies.
