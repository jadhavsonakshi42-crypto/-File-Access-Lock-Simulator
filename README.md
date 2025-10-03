# -File-Access-Lock-Simulator
#include <stdio.h>

int main() {
    int inputNumber;

    printf("File Access Lock Simulator\n");
    printf("Enter any number: ");
    scanf("%d", &inputNumber);

    if (inputNumber % 2 == 0) {
        printf("Even number entered. File is UNLOCKED (OFF)\n");
    } 
    else {
        printf("Odd number entered. File is LOCKED (ON)\n");
    }

    return 0;
}

