# Bank Management System (C++)

A console-based **Bank Management System** developed in **C++** using Object-Oriented Programming (OOP) concepts. The application allows users to create and manage bank accounts with secure PIN authentication while storing account details permanently using binary file handling.

---

## 📌 Features

- Create a new bank account
- Secure 4-digit PIN authentication
- Deposit money
- Withdraw money
- Check account balance
- List all bank accounts
- Close an existing account
- Automatic account number generation
- Persistent data storage using binary files
- Transaction logging with timestamps
- Input validation for improved reliability

---

## 🛠️ Technologies Used

- C++
- Object-Oriented Programming (OOP)
- STL (Vector, String)
- File Handling (Binary Files)
- Makefile
- GCC Compiler

---

## 📂 Project Structure

```
BankManagementSystem/
│── Account.h          # Account class declaration
│── Account.cpp        # Account class implementation
│── Bank.h             # Bank class declaration
│── Bank.cpp           # Bank class implementation
│── main.cpp           # Main menu and program execution
│── Makefile           # Build automation
│── data/
│    ├── accounts.dat      # Stores account information
│    └── transactions.log  # Stores transaction history
```

---

## ⚙️ How It Works

### 1. Create Account
- Enter account holder name
- Set a 4-digit PIN
- Select account type (Savings/Current)
- Deposit an initial amount
- System automatically generates a unique account number

### 2. Deposit Money
- Enter account number
- Enter PIN
- Enter deposit amount

### 3. Withdraw Money
- Authenticate using account number and PIN
- Enter withdrawal amount
- System checks available balance before processing

### 4. Check Balance
Displays:
- Account Holder Name
- Account Type
- Current Balance

### 5. List All Accounts
Displays all registered accounts in tabular format.

### 6. Close Account
After PIN verification and confirmation, the account is permanently removed.

---

## 💾 Data Storage

The project uses binary file handling to permanently store account information.

- `accounts.dat` → Stores all account records
- `transactions.log` → Records every transaction with timestamps

All data remains available even after restarting the application.

---

## 🔒 Security Features

- 4-digit PIN authentication
- PIN verification before every transaction
- Prevents invalid deposits
- Prevents overdraft withdrawals
- Input validation for numeric values

---

## ▶️ Compilation

Using Makefile:

```bash
make
```

Run the application:

```bash
make run
```

Or manually compile:

```bash
g++ -std=c++17 main.cpp Account.cpp Bank.cpp -o bank_app
```

Run:

```bash
./bank_app
```

---

## 📋 Menu Options

```
===== BANK MANAGEMENT SYSTEM =====

1. Create New Account
2. Deposit
3. Withdraw
4. Check Balance
5. List All Accounts
6. Close Account
7. Exit
```

---

## 📖 OOP Concepts Used

- Classes and Objects
- Encapsulation
- Constructors
- Data Abstraction
- Member Functions
- File Persistence

---

## 🚀 Future Enhancements

- User login system
- Password encryption
- Interest calculation
- Fund transfer between accounts
- Mini statement generation
- Admin dashboard
- Graphical User Interface (GUI)
- Database integration (MySQL)

---

## 👩‍💻 Author

**Gouripriya Thirupati Sircilla**

B.Tech – Data Science Student

---

## 📄 License

This project is developed for educational and learning purposes.
