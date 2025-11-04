# ATM-Cash-Withdrawal-System
    Language: C    What is project: Simulates an ATM system with balance checking, cash deposit, withdrawal, and exit menu.    Key Concepts Used: Switch Case, Loops, Conditional Logic, Real-World Application Flow.
#include <stdio.h>

int main() {
    int pin = 1234, userPin, choice;
    float balance = 5000, amount;

    printf("Enter ATM PIN: ");
    scanf("%d", &userPin);

    if(userPin != pin) {
        printf("Incorrect PIN! Access Denied.\n");
        return 0;
    }

    while(1) {
        printf("\n----- ATM MENU -----\n");
        printf("1. Check Balance\n");
        printf("2. Withdraw Money\n");
        printf("3. Deposit Money\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                printf("Current Balance: %.2f\n", balance);
                break;
            case 2:
                printf("Enter amount to withdraw: ");
                scanf("%f", &amount);
                if(amount <= balance)
                    balance -= amount;
                else
                    printf("Insufficient Balance!\n");
                break;
            case 3:
                printf("Enter amount to deposit: ");
                scanf("%f", &amount);
                balance += amount;
                break;
            case 4:
                printf("Thank You for Using ATM.\n");
                return 0;
            default:
                printf("Invalid Choice!\n");
        }
    }
}
