#include <iostream>
using namespace std;

class BankAccount
{
private:
    string name;
    int accountNumber;
    double balance;

public:
    // Constructor
    BankAccount(string n, int accNo, double bal)
    {
        name = n;
        accountNumber = accNo;
        balance = bal;
    }

    // Deposit Function
    void deposit(double amount)
    {
        balance = balance + amount;
        cout << "Amount Deposited Successfully!" << endl;
    }

    // Withdraw Function
    void withdraw(double amount)
    {
        if (amount <= balance)
        {
            balance = balance - amount;
            cout << "Amount Withdrawn Successfully!" << endl;
        }
        else
        {
            cout << "Insufficient Balance!" << endl;
        }
    }

    // Display Function
    void display()
    {
        cout << "\nAccount Holder Name: " << name << endl;
        cout << "Account Number: " << accountNumber << endl;
        cout << "Current Balance: " << balance << endl;
    }
};

int main()
{
    BankAccount acc("Miruthula", 12345, 10000);

    acc.display();
    acc.deposit(2000);
    acc.withdraw(1500);
    acc.display();

    return 0;
}
